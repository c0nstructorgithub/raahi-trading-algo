# Wave Strategy Explanation

This document explains the logic, indicators, and components of the `WaveStrategy` implemented in `strategy/wave.py`.

## Overview
The Wave Strategy is a **grid trading system** that attempts to capture profits from market oscillations ("waves") by placing buy and sell orders at calculated gaps from the current market price. It dynamically adjusts these gaps based on the current position imbalance and employs Greek-based risk management (Delta) to restrict trades when the portfolio becomes too skewed.

## Algorithm Logic Table

| Component | Description | Logic / Formula | Parameters Involved |
| :--- | :--- | :--- | :--- |
| **Core Concept** | Grid / Wave Trading | Simultaneously places (or tracks) potential BUY and SELL orders at fixed distances (gaps) from the current market price to profit from volatility. | `buy_gap`, `sell_gap` |
| **Entry Logic** | Determining Order Prices | Calculates target BUY and SELL prices based on the last traded price (LTP) and configured gaps.<br><br>1. **Base Buy Price:** $LTP - Buy Gap$<br>2. **Base Sell Price:** $LTP + Sell Gap$<br><br>These gaps are dynamically scaled (see Scaling). | `buy_gap`, `sell_gap`, `scraper_last_price` |
| **Position Scaling** | Dynamic Gap Adjustment | Adjusts the buy/sell gaps based on the current net position ("Imbalance"). If the strategy is already long, it widens the BUY gap (making it harder to buy more) and keeps the SELL gap normal, and vice-versa.<br><br>**Multiplier Scale:**<br>- **Neutral (0):** 1.0x Buy, 1.0x Sell<br>- **Long (+1 to +10):** Buy Gap $\times$ (1.3 to 15.0), Sell Gap $\times$ 1.0<br>- **Short (-1 to -10):** Buy Gap $\times$ 1.0, Sell Gap $\times$ (1.3 to 15.0) | `multiplier_scale` (hardcoded list), `current_diff_scale` (net position / lot size) |
| **Risk Management** | Portfolio Delta Restrictions | Monitors the total **Delta** of the portfolio (Futures + Options). If Delta exceeds defined limits, it restricts new orders that would worsen the risk.<br><br>- **Delta < Min Limit:** Restrict selling (already too short).<br>- **Delta > Max Limit:** Restrict buying (already too long). | `min_nifty_delta`, `max_nifty_delta` (and for BankNifty), `interest_rate`, `todays_volatility` |
| **Option Buying Restriction** | Long Option Control | **Configurable Logic:** Prevents adding to long option positions (CE/PE) if a position already exists. This prevents "pyramiding" into losing option trades.<br><br>- **If Enabled (`true`):** If `current_net > 0`, restricts BUY orders.<br>- **If Disabled (`false`):** Allows buying more options (averaging/scaling). | `restrict_options_buying` (New Config) |
| **Execution** | Order Placement | Places LIMIT orders at the calculated prices. Supports a "Cool-off" period to let prices settle before finalizing the order price. | `cool_off_time`, `order_type` (LIMIT), `quantity` |
| **Greeks Calculation** | Delta Calculation | Uses the **Black-Scholes** model (via `mibian` library) to calculate the Delta of option positions.<br>- **Call Delta:** $0$ to $1$<br>- **Put Delta:** $-1$ to $0$<br>- **Futures Delta:** $1$ (per quantity) | `mibian`, `interest_rate`, `todays_volatility`, `days_to_expiry` |

## Execution Flow

The strategy follows a continuous cycle of **Order Placement -> Monitoring -> Execution -> Reset**:

1.  **Startup & Initialization:**
    *   Loads configuration (YAML/CLI args).
    *   Connects to the Broker (Zerodha/Fyers).
    *   Downloads instrument list and subscribes to Websocket updates (ticks & orders).
    *   Checks initial Net Position.

2.  **Initial Wave Order:**
    *   Calls `place_wave_order()` immediately if no orders are active.
    *   Calculates BUY and SELL prices based on current LTP and Gaps.
    *   Places **LIMIT** orders for both Buy and Sell sides (unless restricted by Delta or Config).

3.  **Active Monitoring Loop (Event-Driven & Periodic):**

    *   **Scenario A: Order Execution (The "Wave" Trigger)**
        *   **Event:** An order (e.g., BUY) is **FILLED** at the Limit Price.
        *   **Action:**
            1.  The strategy detects the trade via Websocket (`handle_order_update`).
            2.  **One-Cancels-Other (OCO):** It immediately cancels the pending opposite order (e.g., the SELL order).
            3.  Updates the `scraper_last_price` to the price at which the trade occurred.
            4.  **New Cycle:** Triggers `place_wave_order()` to set up a *new* pair of brackets around this *new* price level.

    *   **Scenario B: Periodic Check (Every 60s)**
        *   The main loop wakes up to check system health.
        *   **Restriction Check:** It recalculates Portfolio Delta.
            *   If market conditions changed and the *existing* open orders now violate Delta limits (e.g., market moved, making us too Delta positive), it **cancels** the dangerous orders.
        *   **Safety Net:** If it finds no active orders (and none were just filled), it triggers `place_wave_order()` to ensure the strategy remains active.

    *   **Scenario C: Order Cancellation/Rejection**
        *   If an order is cancelled manually or rejected by the broker, the strategy cleans up the internal state (`_remove_order`).
        *   The Periodic Check will eventually detect "No Active Orders" and restart the cycle.

## Key Indicators & Metrics

1.  **Position Imbalance (`current_diff_scale`):**
    *   Measures how "long" or "short" the strategy currently is compared to the start.
    *   Formula: `(Current Net Position - Initial Position) / Quantity` (approx).
    *   Used to determine the **Multiplier** for gaps.

2.  **Portfolio Delta:**
    *   The sum of Deltas for all open positions for the underlying index (e.g., NIFTY).
    *   Used as a "hard stop" or filter to prevent the strategy from taking excessive directional risk.

## How to Configure for Options

To make this strategy work effectively for buying options (which was the user's specific request):

1.  **Disable Option Buying Restriction:**
    *   Set `restrict_options_buying: false` in `strategy/configs/wave.yml` or use `--restrict-options-buying false`.
    *   *Why?* The default logic assumes you only want one "shot" at a long option trade. Disabling this allows the grid logic (buying lower) to work for options too.

2.  **Adjust Gaps:**
    *   Options have lower prices than Futures. A 25-point gap on a Future (value ~25,000) is small. A 25-point gap on an Option (value ~100-500) is huge.
    *   **Action:** Reduce `buy_gap` and `sell_gap` to values appropriate for option premiums (e.g., 5, 10, or 20 points).

3.  **Monitor Delta:**
    *   Ensure `min_nifty_delta` and `max_nifty_delta` are wide enough to accommodate the leverage of options, or adjust them to control your desired risk exposure.
