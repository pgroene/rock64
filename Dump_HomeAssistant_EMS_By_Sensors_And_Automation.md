# Custom Cost-Minimizing Battery EMS for Deye 10 kW + 30.72 kWh LiFePO4 & Tibber (2026 Saldering & 2027 Ready)

This post shares my complete, self-contained **Home Assistant Energy Management System (EMS)** built in pure Jinja2 templates and YAML—no external add-ons or cloud optimizers required.

It dynamically controls a **10 kW Deye Hybrid Inverter** paired with a **30.72 kWh battery bank** on **Tibber dynamic hourly pricing** in the Netherlands, with an automatic tax switch (`is_2027_rules`) that transitions from aggressive grid-export arbitrage in **2026** (while *saldering* is still active) to solar self-sufficiency and behind-the-meter optimization on **January 1, 2027**.

---

## Dashboard Overview

![EMS Diagnostics & Live Scoring Dashboard](d8dbc05d-4bbb-485f-9a1d-c059cbe9aab7.jpg)

![Battery SoC, Power Flows & Cumulative Bruto Profit Dashboard](832940cf-17d4-409b-bee7-aef1482f0556.jpg)

---

## How the EMS Works

Instead of relying on static price thresholds, the engine evaluates **six operating states** every update cycle and selects the state with the lowest net marginal cost (`€/h`), factoring in:
* **Round-trip efficiency (`95%`)** and **battery wear (`€ 0.03/kWh`)**
* **2026 vs. 2027 Dutch energy tax & VAT rules** (`is_2027_rules = now().year >= 2027`)
* **Solar forecast headroom (`target_grid_soc`)** so grid charging leaves room for expected PV surplus
* **Sun-aware refill valuation (`solar_covers_refill`)** so the battery discharges on smaller evening peaks when tomorrow's solar will refill it for free
* **True house load isolation (`usage_kw`)** by subtracting battery charge/discharge power (`bat_kw`) from smart-meter grid flows
* **Counterfactual Bruto Savings (`Battery Bruto Savings Rate`)** comparing actual smart-meter cost against a simulated "no battery" baseline

### The 6 EMS States
1. **`CHARGE_GRID`**: Charges from the grid during cheap/best-price windows up to `target_grid_soc` (or `100%` when `buy_price <= 0`).
2. **`SOLAR_CHARGE`**: Stores excess PV (`PV > Load`) unless current export prices beat stored value.
3. **`HOLD_BATTERY`**: Preserves state of charge when discharging isn't yet worthwhile compared to upcoming peaks.
4. **`SELF_CONSUMPTION`**: Normal self-consumption mode when daily price spread is flat (`< € 0.06/kWh`).
5. **`DISCHARGE_HOME`**: Covers house load from the battery whenever `buy_price > refill_cost_per_kwh`.
6. **`DISCHARGE_GRID`**: Exports to the grid during local/evening peaks (respecting the `10.0 kW` inverter AC ceiling and keeping a `20%` SoC reserve).

---

## 1. Template Sensors (`/config/templates_migrated/energy_management.yaml`)

This file contains:
* Exponential moving average (EMA) smoothing sensors for PV and smart-meter grid power
* `Battery Bruto Savings Rate` (`€/h`) for real-time cash-flow tracking
* The master `house_energy_management_mode_2` state engine and all diagnostic attributes

```yaml
- trigger:
    - trigger: state
      entity_id: sensor.inverter_2_pv_power
      not_to:
        - unknown
        - unavailable
  sensor:
    - name: "Inverter 2 PV Power Smooth"
      unique_id: inverter_2_pv_power_smooth
      unit_of_measurement: "W"
      device_class: power
      state: >
        {% set live = trigger.to_state.state | float(0.0) %}
        {% set prev = this.state | float(live) %}
        {{ ((0.25 * live) + (0.75 * prev)) | round(0) }}

- trigger:
    - trigger: state
      entity_id: sensor.smartmeter_power_consumption_2
      not_to:
        - unknown
        - unavailable
  sensor:
    - name: "Smartmeter Net Grid Smooth"
      unique_id: smartmeter_net_grid_smooth
      unit_of_measurement: "W"
      device_class: power
      state: >
        {% set live = trigger.to_state.state | float(0.0) %}
        {% set prev = this.state | float(live) %}
        {{ ((0.25 * live) + (0.75 * prev)) | round(0) }}

- trigger:
    - trigger: state
      entity_id: sensor.smartmeter_power_production_2
      not_to:
        - unknown
        - unavailable
  sensor:
    - name: "Smartmeter Grid Export Smooth"
      unique_id: smartmeter_grid_export_smooth
      unit_of_measurement: "W"
      device_class: power
      state: >
        {% set live = trigger.to_state.state | float(0.0) %}
        {% set prev = this.state | float(live) %}
        {{ ((0.25 * live) + (0.75 * prev)) | round(0) }}

- trigger:
    - trigger: time_pattern
      seconds: "/15"
  sensor:
    - name: "Current Power Usage"
      unique_id: current_power_usage
      unit_of_measurement: "W"
      device_class: power
      state: >
        {{ (states('sensor.inverter_2_pv_power_smooth') | float(0)
            - states('sensor.smartmeter_grid_export_smooth') | float(0)
            + states('sensor.smartmeter_net_grid_smooth') | float(0)) | round(0) }}

    - name: "Battery Bruto Savings Rate"
      unique_id: battery_bruto_savings_rate
      unit_of_measurement: "€/h"
      state_class: measurement
      icon: mdi:scale-balance
      state: >
        {% set mode_entity = 'sensor.house_energy_management_mode_2_2' if states('sensor.house_energy_management_mode_2_2') not in ['unknown', 'unavailable'] else 'sensor.house_energy_management_mode_2' %}
        {% set buy = state_attr(mode_entity, 'buy_price') | float(0) %}
        {% set sell = state_attr(mode_entity, 'sell_price') | float(0) %}
        {% set pv_kw = state_attr(mode_entity, 'pv_kw') | float(0) %}
        {% set grid_out_kw = state_attr(mode_entity, 'grid_out_kw') | float(0) %}
        {% set bat_kw = state_attr(mode_entity, 'bat_kw') | float(0) %}

        {% if bat_kw > 0 %}
          {# Discharging: split between grid export (at sell_price) and house self-use (at buy_price) #}
          {% set bat_to_grid = [bat_kw, grid_out_kw] | min %}
          {% set bat_to_home = [bat_kw - bat_to_grid, 0.0] | max %}
          {{ ((bat_to_home * buy) + (bat_to_grid * sell)) | round(4) }}
        {% elif bat_kw < 0 %}
          {# Charging: PV surplus used costs lost export (sell_price); remainder comes from grid (buy_price) #}
          {% set chg_kw = bat_kw | abs %}
          {% set pv_avail = [pv_kw - grid_out_kw, 0.0] | max %}
          {% set from_pv = [chg_kw, pv_avail] | min %}
          {% set from_grid = [chg_kw - from_pv, 0.0] | max %}
          {{ (- (from_pv * sell) - (from_grid * buy)) | round(4) }}
        {% else %}
          0.0
        {% endif %}

    - name: house energy management mode 2
      unique_id: house_energy_management_mode_2
      device_class: enum
      state: >
        {% set raw_diag = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}
        {% set data = (raw_diag | from_json) if raw_diag is string else (raw_diag if raw_diag is mapping else {}) %}
        {% if 'next_state' in data %}
          {% set self_entity = states['sensor.house_energy_management_mode_2_2'] %}
          {% set valid_states = ['CHARGE_GRID', 'SOLAR_CHARGE', 'HOLD_BATTERY', 'SELF_CONSUMPTION', 'DISCHARGE_HOME', 'DISCHARGE_GRID'] %}
          {% set prev_state = self_entity.state if (self_entity is not none and self_entity.state in valid_states) else 'HOLD_BATTERY' %}
          {% set seconds_in_state = (as_timestamp(now()) - as_timestamp(self_entity.last_changed)) if (self_entity is not none and self_entity.last_changed is not none) else 999 %}
          {% set next_state = data.next_state %}
          {% set urgent_override = next_state in ['CHARGE_GRID', 'DISCHARGE_GRID'] %}
          {% if prev_state in valid_states and next_state != prev_state and not urgent_override and seconds_in_state < 120 %}
            {{ prev_state }}
          {% else %}
            {{ next_state }}
          {% endif %}
        {% else %}
          SELF_CONSUMPTION
        {% endif %}
      attributes:
        options: "{{ ['CHARGE_GRID', 'SOLAR_CHARGE', 'HOLD_BATTERY', 'SELF_CONSUMPTION', 'DISCHARGE_HOME', 'DISCHARGE_GRID'] }}"

        # --- MASTER DIAGNOSTICS ENGINE (CALCULATED ONCE PER UPDATE) ---
        diagnostics: >-
          {%- set raw_check = (
            states('sensor.inverter_2_pv_power') | float(-100000) +
            states('sensor.smartmeter_power_production_2') | float(-100000) +
            states('sensor.smartmeter_power_consumption_2') | float(-100000) +
            states('sensor.huisje_current_electricity_price') | float(-100000) +
            states('sensor.inverter_2_battery') | float(-100000)
          ) -%}
          {%- if raw_check < -50000 -%}
            {{ {'healthy': false, 'next_state': 'SELF_CONSUMPTION'} }}
          {%- else -%}
            {%- set self_entity = states['sensor.house_energy_management_mode_2_2'] -%}
            {%- set valid_states = ['CHARGE_GRID', 'SOLAR_CHARGE', 'HOLD_BATTERY', 'SELF_CONSUMPTION', 'DISCHARGE_HOME', 'DISCHARGE_GRID'] -%}
            {%- set prev_state = self_entity.state if (self_entity is not none and self_entity.state in valid_states) else 'HOLD_BATTERY' -%}
            {%- set seconds_in_state = ((as_timestamp(now()) - as_timestamp(self_entity.last_changed)) | round(0)) if (self_entity is not none and self_entity.last_changed is not none) else 999 -%}

            {%- set balancing_on = is_state('input_boolean.battery_balancing', 'on') -%}
            {%- set bat_cap = 30.72 -%}
            {%- set inv_max_kw = 10.0 -%}
            {%- set bat_max_kw = (150.0 * 51.2) / 1000.0 -%}
            {%- set eff = 0.95 -%}
            {%- set wear_cost = 0.03 -%}
            {%- set soc_min = 10.0 -%}
            {%- set soc_max = 100.0 if balancing_on else 95.0 -%}
            {%- set vat_rate = 1.21 -%}

            {%- set is_2027_rules = now().year >= 2027 -%}
            {%- set energy_tax_excl = 0.0880 if is_2027_rules else 0.0 -%}
            {%- set tibber_markup_excl = 0.0248 if is_2027_rules else 0.0 -%}
            {%- set tibber_sell_fee = 0.0 if is_2027_rules else 0.0248 -%}

            {%- set pv_kw = (states('sensor.inverter_2_pv_power_smooth') | float(states('sensor.inverter_2_pv_power') | float(0.0))) / 1000.0 -%}
            {%- set grid_in_kw = (states('sensor.smartmeter_net_grid_smooth') | float(states('sensor.smartmeter_power_consumption_2') | float(0.0))) / 1000.0 -%}
            {%- set grid_out_kw = (states('sensor.smartmeter_grid_export_smooth') | float(states('sensor.smartmeter_power_production_2') | float(0.0))) / 1000.0 -%}
            {%- set soc = states('sensor.inverter_2_battery') | float(50.0) -%}
            {%- set bat_kw = (states('sensor.inverter_2_battery_power') | float(0.0)) / 1000.0 -%}
            {%- set usage_kw = [pv_kw + grid_in_kw - grid_out_kw - bat_kw, 0.2] | max -%}

            {%- set solar_today_rem = states('sensor.energy_production_today_remaining_2') | float(0.0) -%}
            {%- set solar_tomorrow = states('sensor.energy_production_tomorrow_2') | float(0.0) -%}
            {%- set daylight_hours_left = [17 - now().hour, 0] | max -%}
            {%- set est_day_load_kwh = daylight_hours_left * usage_kw -%}
            {%- if now().hour < 17 -%}
              {%- set solar_net_surplus_kwh = [solar_today_rem - est_day_load_kwh, 0.0] | max -%}
            {%- else -%}
              {%- set est_tomorrow_day_load = [7.0 * usage_kw, 4.0] | max -%}
              {%- set solar_net_surplus_kwh = [(solar_tomorrow - est_tomorrow_day_load) * 0.70, 0.0] | max -%}
            {%- endif -%}

            {%- set solar_soc_share = (solar_net_surplus_kwh / bat_cap) * 100.0 -%}
            {%- set target_grid_soc = [[soc_max - solar_soc_share, soc_min] | max, soc_max] | min -%}

            {%- set price_entity = 'sensor.huisje_current_electricity_price' -%}
            {%- set raw_buy = states(price_entity) | float(0.0) -%}
            {%- set price_div = 100.0 if raw_buy | abs > 2.0 else 1.0 -%}
            {%- set buy_price = raw_buy / price_div -%}
            {%- set sell_price = (buy_price / vat_rate) - energy_tax_excl - tibber_markup_excl - tibber_sell_fee -%}

            {%- set high_today = (states('sensor.huisje_today_s_highest_price') | float(raw_buy)) / price_div -%}
            {%- set high_tomorrow = (states('sensor.huisje_tomorrow_s_highest_price') | float(0.0)) / price_div -%}
            {%- set low_today = (states('sensor.huisje_today_s_lowest_price') | float(raw_buy)) / price_div -%}
            {%- set low_tomorrow = (states('sensor.huisje_tomorrow_s_lowest_price') | float(low_today * price_div)) / price_div -%}

            {%- set price_level = states('sensor.huisje_current_price_level') | upper -%}
            {%- set best_period = is_state('binary_sensor.huisje_best_price_period', 'on') -%}
            {%- set is_peak_window = is_state('binary_sensor.huisje_peak_price_period', 'on') -%}

            {%- set price_next_4h = (states('sensor.huisje_price_next_4h') | float(raw_buy)) / price_div -%}
            {%- set price_next_6h = (states('sensor.huisje_price_next_6h') | float(raw_buy)) / price_div -%}
            {%- set price_next_8h = (states('sensor.huisje_price_next_8h') | float(raw_buy)) / price_div -%}
            {%- set future_price_max = [price_next_4h, price_next_6h, price_next_8h] | max -%}

            {# --- MEASURE UNTIL NEXT CHARGE DIP (CYCLE LOOK-AHEAD) --- #}
            {%- set raw_today_list = state_attr(price_entity, 'today') or state_attr(price_entity, 'raw_today') or state_attr(price_entity, 'prices') or [] -%}
            {%- set raw_tomorrow_list = state_attr(price_entity, 'tomorrow') or state_attr(price_entity, 'raw_tomorrow') or [] -%}
            {%- set all_raw_slots = (raw_today_list if raw_today_list is iterable and raw_today_list is not string else []) + (raw_tomorrow_list if raw_tomorrow_list is iterable and raw_tomorrow_list is not string else []) -%}

            {%- set ns_upcoming = namespace(items=[], min_p=999.0, slot_mins=60) -%}
            {%- set now_ts = as_timestamp(now()) -%}
            {%- for s in all_raw_slots -%}
              {%- if s is mapping -%}
                {%- set st_str = s.get('startsAt') or s.get('start') or s.get('time') -%}
                {%- set p_val = s.get('total', s.get('price', s.get('value'))) -%}
                {%- if st_str is not none and p_val is not none -%}
                  {%- set st_ts = as_timestamp(st_str, 0) -%}
                  {%- set p_norm = (p_val | float(0.0)) / price_div -%}
                  {%- if ns_upcoming.items | length == 1 -%}
                    {%- set diff_m = ((st_ts - ns_upcoming.items[0].ts) / 60.0) | round(0) | int -%}
                    {%- if diff_m in [15, 30, 60] -%}
                      {%- set ns_upcoming.slot_mins = diff_m -%}
                    {%- endif -%}
                  {%- endif -%}
                  {%- if st_ts >= (now_ts - (ns_upcoming.slot_mins * 60)) -%}
                    {%- set lvl = (s.get('level', '') | string | upper) -%}
                    {%- set ns_upcoming.items = ns_upcoming.items + [{'ts': st_ts, 'p': p_norm, 'lvl': lvl, 'hr': (st_ts | timestamp_custom('%H', true) | int(0))}] -%}
                    {%- if p_norm < ns_upcoming.min_p -%}
                      {%- set ns_upcoming.min_p = p_norm -%}
                    {%- endif -%}
                  {%- endif -%}
                {%- endif -%}
              {%- endif -%}
            {%- endfor -%}

            {%- set has_slot_forecast = (ns_upcoming.items | length) >= 2 -%}
            {%- set dip_price_limit = ns_upcoming.min_p + 0.02 -%}
            {%- set solar_midday_refill = solar_net_surplus_kwh > 5.0 -%}

            {%- set ns_cycle = namespace(prices=[], dip_found=false, dip_price=ns_upcoming.min_p, left_current_dip=false) -%}
            {%- for item in ns_upcoming.items -%}
              {%- set is_dip_slot = (item.p <= dip_price_limit) or (item.lvl in ['CHEAP', 'VERY_CHEAP']) or (solar_midday_refill and item.hr >= 11 and item.hr <= 14) -%}
              {%- if loop.first and is_dip_slot -%}
                {%- set ns_cycle.prices = ns_cycle.prices + [item.p] -%}
              {%- elif not is_dip_slot -%}
                {%- set ns_cycle.left_current_dip = true -%}
                {%- if not ns_cycle.dip_found -%}
                  {%- set ns_cycle.prices = ns_cycle.prices + [item.p] -%}
                {%- endif -%}
              {%- elif is_dip_slot and (ns_cycle.left_current_dip or not loop.first) -%}
                {%- if not ns_cycle.dip_found -%}
                  {%- set ns_cycle.dip_found = true -%}
                  {%- set ns_cycle.dip_price = item.p -%}
                {%- endif -%}
              {%- endif -%}
            {%- endfor -%}

            {%- if has_slot_forecast and (ns_cycle.prices | length) > 0 -%}
              {%- set cycle_peak = ns_cycle.prices | max -%}
              {%- set min_refill_price = ns_cycle.dip_price if ns_cycle.dip_found else ([low_today, low_tomorrow] | min) -%}
              {%- set exportable_kwh = [((soc - (soc_min + 10.0)) / 100.0) * bat_cap, 0.0] | max -%}
              {%- set slots_per_hour = 60.0 / ns_upcoming.slot_mins -%}
              {%- set slots_needed = [((exportable_kwh / bat_max_kw) * slots_per_hour) | round(0, 'ceil') | int, 1] | max -%}
              {%- set sorted_cycle = ns_cycle.prices | sort(reverse=true) -%}
              {%- set top_slice = sorted_cycle[:slots_needed] -%}
              {%- set cycle_sell_floor = (top_slice | min) if (top_slice | length) > 0 else cycle_peak -%}
              {%- set target_peak = cycle_peak -%}
            {%- else -%}
              {%- if now().hour >= 20 and high_tomorrow > 0 -%}
                {%- set target_peak = [high_tomorrow, future_price_max] | max -%}
                {%- set min_refill_price = low_tomorrow -%}
              {%- else -%}
                {%- set target_peak = [high_today, high_tomorrow] | max -%}
                {%- set min_refill_price = [low_today, low_tomorrow] | min -%}
              {%- endif -%}
              {%- set cycle_peak = target_peak -%}
              {%- set cycle_sell_floor = [target_peak - 0.015, future_price_max] | max -%}
            {%- endif -%}

            {%- set peak_sell_net = (target_peak / vat_rate) - energy_tax_excl - tibber_markup_excl - tibber_sell_fee -%}
            {%- set peak_avoid_value = (target_peak * eff) - wear_cost -%}
            {%- set peak_export_value = (peak_sell_net * eff) - wear_cost -%}
            {%- set stored_kwh_value = [[peak_avoid_value, peak_export_value] | max, 0.0] | max -%}

            {%- set solar_covers_refill = solar_net_surplus_kwh >= ((([soc - soc_min, 0.0] | max) / 100.0) * bat_cap * 0.8) and solar_net_surplus_kwh > 2.0 -%}
            {%- set effective_refill_price = [min_refill_price, [sell_price * 0.5, 0.0] | max] | min if solar_covers_refill else min_refill_price -%}
            {%- set refill_cost_per_kwh = (effective_refill_price / eff) + wear_cost -%}

            {%- set effective_soc_cap = soc_max if buy_price <= 0 else target_grid_soc -%}
            {%- set is_cheap_enough = best_period or price_level == 'VERY_CHEAP' or buy_price <= (min_refill_price + 0.015) -%}
            {%- if soc >= effective_soc_cap or not is_cheap_enough -%}
              {%- set cost_charge_grid = 999.0 -%}
            {%- else -%}
              {%- set chg_kw = [bat_max_kw, inv_max_kw] | min -%}
              {%- set import_kw = [usage_kw + chg_kw - pv_kw, 0.0] | max -%}
              {%- set best_bonus = -0.02 if best_period else 0.0 -%}
              {%- set cost_charge_grid = (import_kw * (buy_price + best_bonus)) - (chg_kw * stored_kwh_value) -%}
            {%- endif -%}

            {%- set pv_surplus_kw = [pv_kw - usage_kw, 0.0] | max -%}
            {%- set min_surplus = 0.05 if prev_state == 'SOLAR_CHARGE' else 0.25 -%}
            {%- set good_sell_price_now = (sell_price >= stored_kwh_value) or (buy_price >= cycle_sell_floor and sell_price > refill_cost_per_kwh) -%}
            {%- if pv_surplus_kw <= min_surplus or soc >= soc_max or good_sell_price_now -%}
              {%- set cost_solar_charge = 999.0 -%}
            {%- else -%}
              {%- set to_bat_kw = [pv_surplus_kw, bat_max_kw] | min -%}
              {%- set to_grid_kw = [pv_surplus_kw - to_bat_kw, 0.0] | max -%}
              {%- set cost_solar_charge = -(to_bat_kw * stored_kwh_value) - (to_grid_kw * sell_price) -%}
            {%- endif -%}

            {%- set hold_import_kw = [usage_kw - pv_kw, 0.0] | max -%}
            {%- set hold_export_kw = [pv_kw - usage_kw, 0.0] | max -%}
            {%- set cost_hold_battery = (hold_import_kw * buy_price) - (hold_export_kw * sell_price) -%}

            {%- set spread = target_peak - buy_price -%}
            {%- if spread < 0.06 and buy_price > 0.05 and soc > soc_min -%}
              {%- set cost_self_consumption = cost_hold_battery - 0.01 -%}
            {%- else -%}
              {%- set cost_self_consumption = 999.0 -%}
            {%- endif -%}

            {%- set deficit_kw = [usage_kw - pv_kw, 0.0] | max -%}
            {%- set worth_using_battery = buy_price > refill_cost_per_kwh -%}
            {%- if soc <= soc_min or not worth_using_battery or (pv_surplus_kw > 0.15 and good_sell_price_now) -%}
              {%- set cost_discharge_home = 999.0 -%}
            {%- else -%}
              {%- set bat_cover_kw = [deficit_kw, bat_max_kw] | min -%}
              {%- set rem_import_kw = [deficit_kw - bat_cover_kw, 0.0] | max -%}
              {%- set base_discharge_cost = (rem_import_kw * buy_price) + (bat_cover_kw * refill_cost_per_kwh) -%}
              {%- set cost_discharge_home = [base_discharge_cost, cost_hold_battery] | min - 0.02 -%}
            {%- endif -%}

            {%- set near_local_peak = buy_price >= (cycle_sell_floor - 0.002) -%}
            {%- set wait_for_higher_peak = (cycle_peak > buy_price + 0.015) and (buy_price < cycle_sell_floor) -%}
            {%- set can_profitably_sell = sell_price > refill_cost_per_kwh and near_local_peak and not wait_for_higher_peak -%}
            {%- if soc <= (soc_min + 12.0) or not can_profitably_sell -%}
              {%- set cost_discharge_grid = 999.0 -%}
            {%- else -%}
              {%- set dis_kw = [bat_max_kw, inv_max_kw - pv_kw + usage_kw] | min -%}
              {%- set export_kw = [pv_kw + dis_kw - usage_kw, 0.0] | max -%}
              {%- set cost_discharge_grid = (dis_kw * refill_cost_per_kwh) - (export_kw * sell_price) -%}
            {%- endif -%}

            {%- set costs = {
              'CHARGE_GRID': cost_charge_grid,
              'SOLAR_CHARGE': cost_solar_charge,
              'HOLD_BATTERY': cost_hold_battery,
              'SELF_CONSUMPTION': cost_self_consumption,
              'DISCHARGE_HOME': cost_discharge_home,
              'DISCHARGE_GRID': cost_discharge_grid
            } -%}
            {%- set next_state = ((costs | dictsort(by='value')) | first | first) | trim -%}

            {{ {
              'healthy': true,
              'next_state': next_state,
              'prev_state': prev_state,
              'seconds_in_state': seconds_in_state,
              'balancing_on': balancing_on,
              'soc_max': soc_max,
              'has_slot_forecast': has_slot_forecast,
              'cycle_slots_count': ns_cycle.prices | length,
              'cycle_peak': cycle_peak | round(4),
              'cycle_sell_floor': cycle_sell_floor | round(4),
              'cost_charge_grid': cost_charge_grid | round(4),
              'cost_solar_charge': cost_solar_charge | round(4),
              'cost_hold_battery': cost_hold_battery | round(4),
              'cost_self_consumption': cost_self_consumption | round(4),
              'cost_discharge_home': cost_discharge_home | round(4),
              'cost_discharge_grid': cost_discharge_grid | round(4),
              'buy_price': buy_price | round(4),
              'sell_price': sell_price | round(4),
              'refill_cost_per_kwh': refill_cost_per_kwh | round(4),
              'effective_refill_price': effective_refill_price | round(4),
              'solar_covers_refill': solar_covers_refill,
              'stored_kwh_value': stored_kwh_value | round(4),
              'peak_avoid_value': peak_avoid_value | round(4),
              'peak_export_value': peak_export_value | round(4),
              'target_peak': target_peak | round(4),
              'min_refill_price': min_refill_price | round(4),
              'future_price_max': future_price_max | round(4),
              'spread': spread | round(4),
              'soc': soc | round(1),
              'bat_kw': bat_kw | round(3),
              'target_grid_soc': target_grid_soc | round(1),
              'effective_soc_cap': effective_soc_cap | round(1),
              'solar_net_surplus_kwh': solar_net_surplus_kwh | round(2),
              'pv_kw': pv_kw | round(3),
              'usage_kw': usage_kw | round(3),
              'grid_in_kw': grid_in_kw | round(3),
              'grid_out_kw': grid_out_kw | round(3),
              'pv_surplus_kw': pv_surplus_kw | round(3),
              'deficit_kw': deficit_kw | round(3),
              'is_2027_rules': is_2027_rules,
              'is_cheap_enough': is_cheap_enough,
              'good_sell_price_now': good_sell_price_now,
              'worth_using_battery': worth_using_battery,
              'near_local_peak': near_local_peak,
              'evening_near_peak': near_local_peak,
              'wait_for_higher_peak': wait_for_higher_peak,
              'can_profitably_sell': can_profitably_sell
            } }}
          {%- endif -%}

        # --- INDIVIDUAL STATE COST ATTRIBUTES ---
        cost_charge_grid: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_charge_grid') }}"
        cost_solar_charge: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_solar_charge') }}"
        cost_hold_battery: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_hold_battery') }}"
        cost_self_consumption: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_self_consumption') }}"
        cost_discharge_home: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_discharge_home') }}"
        cost_discharge_grid: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cost_discharge_grid') }}"

        # --- INDIVIDUAL INTERMEDIATE VARIABLE ATTRIBUTES ---
        balancing_on: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('balancing_on') }}"
        soc_max: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('soc_max') }}"
        has_slot_forecast: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('has_slot_forecast') }}"
        cycle_slots_count: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cycle_slots_count') }}"
        cycle_peak: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cycle_peak') }}"
        cycle_sell_floor: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('cycle_sell_floor') }}"
        buy_price: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('buy_price') }}"
        sell_price: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('sell_price') }}"
        refill_cost_per_kwh: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('refill_cost_per_kwh') }}"
        effective_refill_price: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('effective_refill_price') }}"
        solar_covers_refill: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('solar_covers_refill') }}"
        stored_kwh_value: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('stored_kwh_value') }}"
        peak_avoid_value: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('peak_avoid_value') }}"
        peak_export_value: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('peak_export_value') }}"
        target_peak: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('target_peak') }}"
        min_refill_price: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('min_refill_price') }}"
        future_price_max: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('future_price_max') }}"
        spread: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('spread') }}"
        soc: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('soc') }}"
        bat_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('bat_kw') }}"
        target_grid_soc: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('target_grid_soc') }}"
        effective_soc_cap: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('effective_soc_cap') }}"
        solar_net_surplus_kwh: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('solar_net_surplus_kwh') }}"
        pv_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('pv_kw') }}"
        usage_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('usage_kw') }}"
        grid_in_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('grid_in_kw') }}"
        grid_out_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('grid_out_kw') }}"
        pv_surplus_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('pv_surplus_kw') }}"
        deficit_kw: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('deficit_kw') }}"
        is_2027_rules: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('is_2027_rules') }}"
        is_cheap_enough: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('is_cheap_enough') }}"
        good_sell_price_now: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('good_sell_price_now') }}"
        worth_using_battery: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('worth_using_battery') }}"
        near_local_peak: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('near_local_peak') }}"
        evening_near_peak: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('evening_near_peak') }}"
        wait_for_higher_peak: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('wait_for_higher_peak') }}"
        can_profitably_sell: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('can_profitably_sell') }}"
        prev_state: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('prev_state') }}"
        seconds_in_state: "{% set d = state_attr('sensor.house_energy_management_mode_2_2', 'diagnostics') %}{{ ((d | from_json) if d is string else (d if d is mapping else {})).get('seconds_in_state') }}"
```

### Cumulative Bruto Savings Helpers (`configuration.yaml`)
To track cumulative profit in Euros (`€`), pair `sensor.battery_bruto_savings_rate` with a Riemann sum integration sensor and Utility Meter:

```yaml
sensor:
  - platform: integration
    source: sensor.battery_bruto_savings_rate
    name: "Battery Bruto Savings Total"
    unique_id: battery_bruto_savings_total
    method: left
    unit_time: h
    round: 4

utility_meter:
  battery_bruto_savings_15m:
    source: sensor.battery_bruto_savings_total
    cycle: quarter-hourly
  battery_bruto_savings_daily:
    source: sensor.battery_bruto_savings_total
    cycle: daily
  battery_bruto_savings_monthly:
    source: sensor.battery_bruto_savings_total
    cycle: monthly
```

---

## 2. Deye Inverter Execution Automation (`automations.yaml`)

This automation translates the active EMS state into Deye Time-of-Use / work-mode registers (`Zero Export To CT`, grid charge enable/current, and sell-first / discharge power):

```yaml
alias: "EMS - Apply Deye Inverter Mode"
description: "Maps sensor.house_energy_management_mode_2_2 states to Deye hybrid inverter registers"
mode: single
trigger:
  - platform: state
    entity_id: sensor.house_energy_management_mode_2_2
  - platform: homeassistant
    event: start
action:
  - variables:
      mode: "{{ states('sensor.house_energy_management_mode_2_2') }}"
      target_soc: "{{ state_attr('sensor.house_energy_management_mode_2_2', 'effective_soc_cap') | int(90) }}"
  - choose:
      # 1. CHARGE FROM GRID (Cheap Tibber window)
      - conditions:
          - condition: template
            value_template: "{{ mode == 'CHARGE_GRID' }}"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.inverter_2_work_mode
            data:
              option: "Zero Export To CT"
          - service: switch.turn_on
            target:
              entity_id: switch.inverter_2_battery_grid_charging
          - service: number.set_value
            target:
              entity_id: number.inverter_2_battery_max_charging_current
            data:
              value: 150
          - service: number.set_value
            target:
              entity_id: number.inverter_2_program_1_soc
            data:
              value: "{{ target_soc }}"

      # 2. SOLAR CHARGE ONLY (Store PV surplus, block grid charging)
      - conditions:
          - condition: template
            value_template: "{{ mode == 'SOLAR_CHARGE' }}"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.inverter_2_work_mode
            data:
              option: "Zero Export To CT"
          - service: switch.turn_off
            target:
              entity_id: switch.inverter_2_battery_grid_charging
          - service: number.set_value
            target:
              entity_id: number.inverter_2_battery_max_discharging_current
            data:
              value: 0

      # 3. HOLD BATTERY (Save SoC for upcoming price peak)
      - conditions:
          - condition: template
            value_template: "{{ mode == 'HOLD_BATTERY' }}"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.inverter_2_work_mode
            data:
              option: "Zero Export To CT"
          - service: switch.turn_off
            target:
              entity_id: switch.inverter_2_battery_grid_charging
          - service: number.set_value
            target:
              entity_id: number.inverter_2_battery_max_discharging_current
            data:
              value: 0

      # 4. DISCHARGE TO GRID (Export peak arbitrage)
      - conditions:
          - condition: template
            value_template: "{{ mode == 'DISCHARGE_GRID' }}"
        sequence:
          - service: switch.turn_off
            target:
              entity_id: switch.inverter_2_battery_grid_charging
          - service: number.set_value
            target:
              entity_id: number.inverter_2_battery_max_discharging_current
            data:
              value: 150
          - service: number.set_value
            target:
              entity_id: number.inverter_2_program_1_soc
            data:
              value: 20
          - service: select.select_option
            target:
              entity_id: select.inverter_2_work_mode
            data:
              option: "Selling First"

      # 5. DISCHARGE TO HOME / SELF CONSUMPTION
      - conditions:
          - condition: template
            value_template: "{{ mode in ['DISCHARGE_HOME', 'SELF_CONSUMPTION'] }}"
        sequence:
          - service: select.select_option
            target:
              entity_id: select.inverter_2_work_mode
            data:
              option: "Zero Export To CT"
          - service: switch.turn_off
            target:
              entity_id: switch.inverter_2_battery_grid_charging
          - service: number.set_value
            target:
              entity_id: number.inverter_2_battery_max_discharging_current
            data:
              value: 150
          - service: number.set_value
            target:
              entity_id: number.inverter_2_program_1_soc
            data:
              value: 8
```

---

## 3. Dashboard Markdown Cards

### A. Current Price, Valuation & 6-State Live Gate Breakdown
```yaml
type: markdown
title: "⚡ Current Price & Battery Valuation"
content: >-
  {% set e = 'sensor.house_energy_management_mode_2_2' %}
  {% set mode = states(e) %}
  | Metric | Value | Notes |
  | :--- | :--- | :--- |
  | **Buy Price** | `€ {{ '%.4f' | format(state_attr(e, 'buy_price') | float(0)) }}` | Spread to peak: `€ {{ '%.3f' | format(state_attr(e, 'spread') | float(0)) }}` |
  | **Sell Price** | `€ {{ '%.4f' | format(state_attr(e, 'sell_price') | float(0)) }}` | {{ '2027 No-Salderen' if state_attr(e, 'is_2027_rules') else '2026 Salderen (-€0.0248 fee)' }} |
  | **Stored kWh Value** | `€ {{ '%.4f' | format(state_attr(e, 'stored_kwh_value') | float(0)) }}` | Avoid: `€{{ '%.3f' | format(state_attr(e, 'peak_avoid_value') | float(0)) }}` / Export: `€{{ '%.3f' | format(state_attr(e, 'peak_export_value') | float(0)) }}` |
  | **Refill Cost / kWh** | `€ {{ '%.4f' | format(state_attr(e, 'refill_cost_per_kwh') | float(0)) }}` | Eff refill: `€{{ '%.3f' | format(state_attr(e, 'effective_refill_price') | float(0)) }}` (Solar covers: `{{ state_attr(e, 'solar_covers_refill') }}`) |

  **Forecast & Headroom:**
  * **Target Peak / Next 8h Max:** `€ {{ '%.3f' | format(state_attr(e, 'target_peak') | float(0)) }}` / `€ {{ '%.3f' | format(state_attr(e, 'future_price_max') | float(0)) }}`
  * **Battery SoC / Charge Cap:** `{{ state_attr(e, 'soc') }}%` / `{{ state_attr(e, 'effective_soc_cap') }}%` *(Solar reserve: `{{ state_attr(e, 'solar_net_surplus_kwh') }} kWh`)*
  * **Active Mode:** `{{ mode }}` *(Locked `{{ state_attr(e, 'seconds_in_state') }}s`)*
```

### B. EMS All States — Price Borders & Gate Conditions
```yaml
type: markdown
title: "EMS All States — Price Borders & Gate Conditions"
content: >-
  {% set e = 'sensor.house_energy_management_mode_2_2' %}
  {% set mode = states(e) %}
  {% set buy = state_attr(e, 'buy_price') | float(0) %}
  {% set sell = state_attr(e, 'sell_price') | float(0) %}
  {% set refill = state_attr(e, 'refill_cost_per_kwh') | float(0) %}
  {% set stored = state_attr(e, 'stored_kwh_value') | float(0) %}
  {% set soc = state_attr(e, 'soc') | float(0) %}
  {% set cap = state_attr(e, 'effective_soc_cap') | float(100) %}
  {% set pv_w = (state_attr(e, 'pv_kw') | float(0) * 1000) | round(0) %}
  {% set load_w = (state_attr(e, 'usage_kw') | float(0) * 1000) | round(0) %}
  {% set surp_w = pv_w - load_w %}

  **Active Mode:** `{{ mode }}` · **SoC:** `{{ soc }}% / {{ cap }}%` · **PV / Load:** `{{ pv_w }} W / {{ load_w }} W`
  **Buy / Sell:** `€ {{ '%.4f' | format(buy) }} / € {{ '%.4f' | format(sell) }}` · **Spread to Peak:** `€ {{ '%.3f' | format(state_attr(e, 'spread') | float(0)) }}`

  | EMS State | Price Border / Trigger | Gate / Gap | Status |
  | :--- | :--- | :--- | :--- |
  | **Charge Grid** (`CHARGE_GRID`) | **Cheap window & SoC < {{ cap }}%** | `{{ '%+.4f' | format(stored - buy) }} €/kWh` (Cheap: `{{ state_attr(e, 'is_cheap_enough') }}`) | {{ '🟡 ACTIVE' if mode == 'CHARGE_GRID' else ('🟢 Ready' if state_attr(e, 'cost_charge_grid') | float(999) < 900 else '⚪ Blocked') }} |
  | **Solar Charge** (`SOLAR_CHARGE`) | **PV > Load** (Surplus solar) | `{{ surp_w }} W` surplus (SoC < 100%) | {{ '🟡 ACTIVE' if mode == 'SOLAR_CHARGE' else ('🟢 Ready' if surp_w > 250 else '⚪ No Surplus') }} |
  | **Hold Battery** (`HOLD_BATTERY`) | **Baseline standby** | Score: `{{ '%.4f' | format(state_attr(e, 'cost_hold_battery') | float(0)) }}` | {{ '🟡 ACTIVE' if mode == 'HOLD_BATTERY' else '⚪ Standby' }} |
  | **Self Consumption** (`SELF_CONSUMPTION`) | **Spread < € 0.06** (Flat prices) | Buy > € 0.05 & SoC > 8% | {{ '🟡 ACTIVE' if mode == 'SELF_CONSUMPTION' else '⚪ Arbitrage' }} |
  | **Discharge Home** (`DISCHARGE_HOME`) | **Buy > € {{ '%.4f' | format(refill) }}** | `{{ '%+.4f' | format(buy - refill) }} €/kWh` | {{ '🟢 ACTIVE' if mode == 'DISCHARGE_HOME' else '⚪ Waiting' }} |
  | **Discharge Grid** (`DISCHARGE_GRID`) | **Sell > € {{ '%.4f' | format(refill) }} & Peak** | `{{ '%+.4f' | format(sell - refill) }} €/kWh` (SoC > 20%) | {{ '🟢 ACTIVE' if mode == 'DISCHARGE_GRID' else ('🟢 Ready' if state_attr(e, 'can_profitably_sell') else '⚪ Blocked') }} |

  *Target Peak: € {{ '%.3f' | format(state_attr(e, 'target_peak') | float(0)) }} · Stored kWh Value: € {{ '%.4f' | format(stored) }} (95% eff, €0.03 wear)*
```

### C. Battery Financial & Realized Bruto Savings Report
```yaml
type: markdown
title: "🏦 Battery Financial & EMS Performance Report"
content: >-
  {% set e = 'sensor.house_energy_management_mode_2_2' %}
  {% set buy = state_attr(e, 'buy_price') | float(0) %}
  {% set sell = state_attr(e, 'sell_price') | float(0) %}
  {% set pv_kw = state_attr(e, 'pv_kw') | float(0) %}
  {% set usage_kw = state_attr(e, 'usage_kw') | float(0) %}
  {% set grid_in_kw = state_attr(e, 'grid_in_kw') | float(0) %}
  {% set grid_out_kw = state_attr(e, 'grid_out_kw') | float(0) %}

  {% set no_bat_in = [usage_kw - pv_kw, 0.0] | max %}
  {% set no_bat_out = [pv_kw - usage_kw, 0.0] | max %}
  {% set cost_without_bat = (no_bat_in * buy) - (no_bat_out * sell) %}
  {% set cost_with_bat = (grid_in_kw * buy) - (grid_out_kw * sell) %}
  {% set live_delta = cost_without_bat - cost_with_bat %}

  ### 💰 Realized Bruto Savings (With vs. Without Battery)

  | Period | Bruto Gain / Investment | Status |
  | :--- | :--- | :--- |
  | **Current 15 Min** | `€ {{ '%.3f' | format(states('sensor.battery_bruto_savings_15m') | float(0)) }}` | {{ '🟢 Earning / Saving' if states('sensor.battery_bruto_savings_15m') | float(0) >= 0 else '🔴 Charging Investment' }} |
  | **Today** | `€ {{ '%.2f' | format(states('sensor.battery_bruto_savings_daily') | float(0)) }}` | {{ '🟢 Net Positive' if states('sensor.battery_bruto_savings_daily') | float(0) >= 0 else '🟠 Net Charging' }} |
  | **This Month** | `€ {{ '%.2f' | format(states('sensor.battery_bruto_savings_monthly') | float(0)) }}` | {{ '🟢 Profitable' if states('sensor.battery_bruto_savings_monthly') | float(0) >= 0 else '🔴 Net Negative' }} |
  | **All-Time Total** | `€ {{ '%.2f' | format(states('sensor.battery_bruto_savings_total') | float(0)) }}` | Cumulative Counter |

  ### ⚡ Live Cash-Flow Comparison (`€/h`)
  * **Without Battery (Counterfactual):** `€ {{ '%.3f' | format(cost_without_bat) }}/h` *(Grid: `{{ '%.2f' | format(no_bat_in) }} kW in / {{ '%.2f' | format(no_bat_out) }} kW out`)*
  * **With Battery (Actual Smart Meter):** `€ {{ '%.3f' | format(cost_with_bat) }}/h` *(Grid: `{{ '%.2f' | format(grid_in_kw) }} kW in / {{ '%.2f' | format(grid_out_kw) }} kW out`)*
  * **Live Bruto Delta:** `{{ '%+.3f' | format(live_delta) }}/h`
```

---

## 4. ApexCharts Graphs

### A. Battery SoC (Colored by EMS Mode), PV, House & Battery Power
```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Battery SoC (Colored by EMS Mode), PV, House & Power
  show_states: true
  colorize_states: true
graph_span: 48h
span:
  end: minute
update_interval: 30s
apex_config:
  chart:
    height: 360
  stroke:
    width: [2.5, 2.5, 2.5, 2.5, 2.5, 2.5, 2.5, 1.5, 1.5, 1.5, 1.5]
    curve: smooth
  legend:
    show: true
  yaxis:
    - id: soc
      min: 0
      max: 100
      decimalsInFloat: 0
      title:
        text: SoC (%)
    - id: power
      opposite: true
      min: -10000
      max: 10000
      decimalsInFloat: 0
      title:
        text: Power (W)
series:
  - entity: sensor.inverter_2_battery
    name: Charge Grid
    yaxis_id: soc
    color: "#3b82f6"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'CHARGE_GRID' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Solar Charge
    yaxis_id: soc
    color: "#facc15"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'SOLAR_CHARGE' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Hold Battery
    yaxis_id: soc
    color: "#94a3b8"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'HOLD_BATTERY' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Self Consumption
    yaxis_id: soc
    color: "#a855f7"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'SELF_CONSUMPTION' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Discharge Home
    yaxis_id: soc
    color: "#22c55e"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'DISCHARGE_HOME' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Discharge Grid
    yaxis_id: soc
    color: "#ef4444"
    show:
      in_header: false
    transform: "return hass.states['sensor.house_energy_management_mode_2_2'].state === 'DISCHARGE_GRID' ? Number(x) : null;"
  - entity: sensor.inverter_2_battery
    name: Current SoC
    yaxis_id: soc
    color: "#38bdf8"
    stroke_width: 0
    show:
      in_chart: false
      in_header: true
  - entity: sensor.current_power_usage
    name: House Usage
    yaxis_id: power
    type: area
    opacity: 0.15
    color: "#f97316"
  - entity: sensor.inverter_2_pv_power_smooth
    name: PV Power
    yaxis_id: power
    type: area
    opacity: 0.2
    color: "#eab308"
  - entity: sensor.inverter_2_battery_power
    name: Charging
    yaxis_id: power
    type: area
    opacity: 0.2
    color: "#22c55e"
    transform: "return Number(x) < 0 ? Number(x) : 0;"
  - entity: sensor.inverter_2_battery_power
    name: Discharging
    yaxis_id: power
    type: area
    opacity: 0.2
    color: "#f43f5e"
    transform: "return Number(x) > 0 ? Number(x) : 0;"
```

### B. Bruto Profit Curve & Cash-Flow Rate (48h)
```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Bruto Profit Curve & Cash-Flow Rate (48h)
  show_states: true
  colorize_states: true
graph_span: 48h
span:
  end: minute
update_interval: 30s
apex_config:
  chart:
    height: 320
  stroke:
    width: [3, 1.5, 1.5]
    curve: smooth
  yaxis:
    - id: cumulative
      decimalsInFloat: 2
      title:
        text: Cumulative (€)
    - id: rate
      opposite: true
      decimalsInFloat: 2
      title:
        text: Cash-Flow Rate (€/h)
series:
  - entity: sensor.battery_bruto_savings_monthly
    name: Cumulative Profit (€)
    yaxis_id: cumulative
    color: "#22c55e"
  - entity: sensor.battery_bruto_savings_rate
    name: Earning / Discharging (+€/h)
    yaxis_id: rate
    type: area
    opacity: 0.25
    color: "#22c55e"
    transform: "return Number(x) > 0 ? Number(x) : 0;"
  - entity: sensor.battery_bruto_savings_rate
    name: Grid Charging Cost (-€/h)
    yaxis_id: rate
    type: area
    opacity: 0.25
    color: "#ef4444"
    transform: "return Number(x) < 0 ? Number(x) : 0;"
```
