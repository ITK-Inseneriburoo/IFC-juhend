# Juhend: Property Set’ide (Pset) täitmise loogika IFC mudelis

## 1. Üldpõhimõtted
- **Üks element võib omada mitut Pset’i korraga.**  
  Näiteks trafo saab elektri-, konstruktsiooni- ja HVAC-andmed samasse objekti.  
- **Elemendi looja täidab kõik oma elemendile olulised väljad kõigis asjakohastes Pset’ides.**  
  Näiteks elektrik, kes mudeldab trafo, täidab kaalu (Structural Pset), soojuseralduse (HVAC Pset) ja elektrilised andmed (Electrical Pset).  
- **Pset’id on temaatilised (arhitektuur, konstruktsioon, elekter, HVAC, üld), mitte distsipliini järgi piiratud.**  
- **Kasuta standardseid Pset’e, kui need on olemas.**  Kui standard ei kata, siis kasuta meie defineeritud distsipliini-Pset’i (nt `Pset_Electrical_ProjectX`).  
- **Kõik andmed tuleb siduda õige ühikuga (m, kg, W, kW, Pa jne).**  See teeb mudeli masinloetavaks ja väldib vigu.  

---

## 2. Rollijaotus
- **Arhitekt** – mudeldab arhitektuursed elemendid ja täidab nende puhul ka vajadusel konstruktsiooni, elektri või üldinfo väljad.  
- **Konstruktor** – mudeldab kandekonstruktsioonid ja täidab nende puhul ka massi, vajadusel elektri- või HVAC-andmeid.  
- **Elektriinsener** – mudeldab elektriseadmed (nt trafod, valgustid) ja täidab nende puhul ka massi, soojuseralduse ja üldinfo.  
- **KVJ-insener** – mudeldab ventilatsiooni- ja kütteseadmed ning täidab nende puhul ka elektrilised, konstruktsioonilised ja üldised omadused.  
- **Kõik distsipliinid** – vastutavad selle eest, et nende loodud elemendi Pset’id oleksid terviklikult täidetud.  

---

## 3. Distsipliinipõhised Pset’id

| **Pset nimi**       | **Sisu** | **Kes täidab?** | **Millal?** |
|----------------------|----------|-----------------|-------------|
| **Pset_01_Architecture** | Arch_01_FireResistance (min), Arch_02_SoundInsulation (dB), Arch_03_UValue (W/m²K), Arch_04_Operable (bool), Arch_05_Finish, Arch_06_Color, Arch_07_GlazingType | Elemendi looja, kui arhitektuursed omadused on asjakohased | Nt sein, aken, uks |
| **Pset_02_Structural**   | Struct_01_Mass (kg), Struct_02_LoadCapacity (kN/m²), Struct_03_MaterialClass (C30/37, S355), Struct_04_DeflectionLimit, Struct_05_InstallationMethod | Elemendi looja, kui elemendil on konstruktsiooniline mõju | Nt trafo, ventilatsiooniseade, põrand |
| **Pset_03_Electrical**   | Elec_01_Voltage (V), Elec_02_Frequency (Hz), Elec_03_Current (A), Elec_04_Power (kW/kVA), Elec_05_Phases (1F/3F), Elec_06_IPClass, Elec_07_Automation (string), Elec_08_CableCrossSection (mm²) | Elemendi looja, kui elemendil on elektrilised omadused | Nt trafo, vent seade, valgusti, aken elektrilise ajamiga |
| **Pset_04_HVAC**         | HVAC_01_Airflow (l/s), HVAC_02_PressureDrop (Pa), HVAC_03_HeatEmission (kW), HVAC_04_CoolingMethod, HVAC_05_FilterClass, HVAC_06_SoundLevel (dB), HVAC_07_DuctDiameter (mm), HVAC_08_Insulation (mm) | Elemendi looja, kui elemendil on HVAC omadused | Nt vent seade, trafo (soojuseraldus), jahutusseade |
| **Pset_05_General**      | Gen_01_BIMID, Gen_02_Classification, Gen_03_Manufacturer, Gen_04_Model, Gen_05_SerialNumber, Gen_06_MaintenanceInterval, Gen_07_Warranty | Elemendi looja (alati täidetakse) | Kõik elemendid |

---

## 4. Loogika kasutajale
- **Elemendi looja täidab kõik oma elemendi jaoks vajalikud Pset väljad.**  
- **Ära dubleeri andmeid** – täida iga omadus ainult ühte kohta (nt mass `Struct_01_Mass`).  
- **Ühel elemendil võib olla mitu Pset’i** – see on normaalne ja soovituslik.  

---

## 5. Näited

### Trafo (mudeldab elektrik)
- **Pset_03_Electrical:**  
  - Elec_01_Voltage: 400/230 V  
  - Elec_04_Power: 250 kVA  
  - Elec_03_Current: 360 A  
  - Elec_07_Automation: Yes  
- **Pset_04_HVAC:**  
  - HVAC_03_HeatEmission: 5 kW  
  - HVAC_04_CoolingMethod: Air-cooled  
- **Pset_02_Structural:**  
  - Struct_01_Mass: 1 200 kg  
  - Struct_05_InstallationMethod: Concrete foundation  
- **Pset_05_General:**  
  - Gen_03_Manufacturer: Siemens  
  - Gen_05_SerialNumber: TRF-123456  
  - Gen_07_Warranty: 5 years  

### Ventilatsiooniseade (mudeldab HVAC)
- **Pset_04_HVAC:**  
  - HVAC_01_Airflow: 2 000 l/s  
  - HVAC_02_PressureDrop: 150 Pa  
  - HVAC_05_FilterClass: F7  
  - HVAC_06_SoundLevel: 45 dB  
- **Pset_03_Electrical:**  
  - Elec_01_Voltage: 400 V  
  - Elec_04_Power: 7,5 kW  
  - Elec_05_Phases: 3F  
  - Elec_07_Automation: Modbus RTU  
- **Pset_02_Structural:**  
  - Struct_01_Mass: 450 kg  
  - Struct_05_InstallationMethod: Suspended from ceiling  
- **Pset_05_General:**  
  - Gen_03_Manufacturer: FläktGroup  
  - Gen_04_Model: VENT-2000  
  - Gen_06_MaintenanceInterval: 1 year  

### Hoone elektriliselt avanev peaukse (mudeldab arhitekt)
- **Pset_01_Architecture:**  
  - Arch_01_FireResistance: EI30  
  - Arch_02_SoundInsulation: 35 dB  
  - Arch_03_UValue: 1.0 W/m²K  
  - Arch_05_Finish: Aluminium with glazing  
- **Pset_03_Electrical:**  
  - Elec_01_Voltage: 24 V DC  
  - Elec_03_Current: 2 A  
  - Elec_07_Automation: Access card system  
- **Pset_02_Structural:**  
  - Struct_01_Mass: 120 kg  
  - Struct_05_InstallationMethod: Hinged to wall  
- **Pset_05_General:**  
  - Gen_03_Manufacturer: Dormakaba  
  - Gen_04_Model: Entravo 500  
  - Gen_07_Warranty: 3 years

