# LAB 69 — Model notes / ملاحظات النموذج

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

Educational only. Not drilling design, not reservoir assessment, not design
certification. Every simplified/empirical model below is labelled in the lab
in both Arabic and English; the CSV sample is labelled synthetic.

## Equations

1. Gradient/reservoir (simplified, labelled): `T(z)=T_s+G·z`;
   `C_bulk=(1-φ)ρ_r c_r+φρ_f c_f`; `HIP=V·C_bulk·(T_res−T_ref)`;
   recoverable `=HIP·RF` with user recovery factor. Proves no reserve.
2. Doublet: `Q_th=ṁ·cp·ΔT`. Wellhead Δp simplified labelled:
   `Δp=f(L/D)ρv²/2` per well plus user reservoir Δp. Breakthrough
   simplified labelled swept-volume: `t=(L²·h·φ·R)/Q_vol`,
   `R=C_bulk/(φρ_f c_f)`; uniform pay, no fractures/dispersion/natural flow.
3. ORC: `η_Carnot=1−T_cold/T_hot` (K), `η=η_II·η_Carnot` (user ηII),
   net after user parasitic fraction; specific brine consumption kg/kWh.
   Flash simplified labelled: `P=ṁ·x·w·η_t` with user steam fraction x and
   specific work w — no real steam/brine properties.
4. Direct-use HX, counterflow, constant cp: `NTU=UA/C_min`,
   `ε=[1−exp(−NTU(1−Cr))]/[1−Cr·exp(−NTU(1−Cr))]` (Cr=1 limit NTU/(1+NTU)),
   `Q=ε·C_min·ΔT_max`, LMTD from terminal differences, UA·LMTD check.
5. GSHP: `COP_Carnot=T_sink/(T_sink−T_source)` (K), `COP=η_II·COP_Carnot`
   (user ηII); ground extraction `=Q_heat−W`; borehole length simplified
   labelled `L=Q_ground/q′` with user specific extraction q′; count rounded
   up; seasonal electricity/cost/emissions from user hours/tariff/factor.
   Real design needs a thermal response test and g-functions.
6. Ground drift simplified labelled lumped volume (not g-function):
   `ΔT/yr=(E_ext−E_inj)·3.6e9·(1−recharge)/(V·C_bulk)` with user effective
   volume and recharge factor; no conduction geometry or groundwater flow.
7. Scaling screen simplified labelled, Langelier-style:
   `LSI=pH−pHs`, `pHs=(9.3+A+B)−(C+D)`; silica ratio vs user solubility;
   chloride band qualitative. Not a geochemical model.
8. Economics simplified labelled: `CRF=r(1+r)^n/[(1+r)^n−1]`;
   LCOE allocates all cost to electricity, LCOH all cost to heat
   (simplified allocation); NPV with user discount rate; simple payback.
9. Strict CSV `month,flow_kg_s,t_prod_c,t_inj_c`: exact header, exactly
   4 columns, strict numeric grammar, positive integer strictly increasing
   month, flow>0, temperatures −50..400 °C, t_prod>t_inj; any bad row
   rejects the whole file with row errors, no silent fixes. Thermal power
   series, labelled linear and exponential (ln P) decline regression with
   R², trapezoidal energy with stated 1 month = 730 h.

## References (educational)

- DiPippo, *Geothermal Power Plants*.
- Dickson & Fanelli, *Geothermal Energy*.
- ASHRAE Handbook — HVAC Applications (ground-source heat pumps).
- Incropera et al., *Fundamentals of Heat and Mass Transfer* (ε-NTU/LMTD).
- Langelier (1936), saturation index.

## Limits

No site data, no permeability or fracture characterisation, no wellbore
two-phase flow, no real fluid properties, no g-function borehole-field
simulation, no geochemistry, no tax/financing structure. Use only for
learning and order-of-magnitude screening with labelled assumptions.
