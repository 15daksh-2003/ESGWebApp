# User Guide

## Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: all sites, data entry, audit logs, user management |
| **Site User** | Data entry for assigned sites, view dashboards |
| **Viewer** | Read-only access to dashboards and data |

## Login

1. Open http://localhost:3000 in your browser
2. Enter the email and password provided by your administrator
3. You'll be redirected to the Dashboard

## Dashboard

The dashboard displays:
- **KPI Cards** — Total emissions, carbon intensity, renewable energy %, production totals
- **Energy Trend** — Monthly bar chart of total energy (GJ) with renewable overlay
- **GHG Scope Breakdown** — Pie chart showing Scope 1/2/3 distribution
- **Site Comparison** — Horizontal bar chart comparing energy across sites

Use the year selector to change the reporting period.

## Data Entry

Navigate to **Data Entry** in the sidebar. The page has 9 tabs:

### Energy & Fuel
1. Select the **Site**, **Month**, and **Year**
2. Enter consumption values for each fuel type:
   - Electricity (kWh), Steam (MT), Coal (MT)
   - Diesel (Litres), Furnace Oil (Litres), LPG (kg)
   - PNG (SCM), Renewable Energy (kWh)
3. Click **Save**
4. The system auto-calculates total energy in GJ

### Water
- Fresh Water (KL), Recycled Water (KL), Rainwater Harvested (KL)
- Total Water Consumption is auto-calculated

### Waste
- Hazardous / Non-Hazardous waste quantities (MT)
- Disposal method tracking (recycled, landfill, incinerated, etc.)

### ETP (Effluent Treatment Plant)
- Inlet/outlet volumes, BOD, COD, TSS, pH levels

### GHG Emissions
- Scope 1 (direct), Scope 2 (indirect), Scope 3 (value chain)
- Activity data, emission factors, CO₂e calculation

### Air Emissions
- SOx, NOx, PM, VOC measurements
- Stack monitoring data

### Sales / Production / Recovery
- Production output (MT / units)
- Sales revenue and quantity
- Material recovery and recycling data

## Audit Log (Admin Only)

The audit log shows an immutable record of all data changes:
- Who made the change
- What table/record was affected
- What action was taken (INSERT, UPDATE, DELETE)
- Timestamp of the change

## User Management (Admin Only)

Navigate to **Users** in the sidebar to:
- View all user accounts
- Create new users with role assignment
- Assign users to specific sites
- Activate/deactivate user accounts
