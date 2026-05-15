# Flyboi VESC configuration exports

VESC Tool motor and app configuration XML files exported for diagnosis and sharing.

## Contents

- **`config_files_for_diagnosis/`** — paired `*_MotorCfg.xml` and `*_AppCfg.xml` exports for several setups (device / nickname in the filename).

Import in [VESC Tool](https://vesc-project.com/vesc_tool) via **Load Motor Configuration** / **Load App Configuration** as appropriate.

## Note

These files are machine exports; **`ConfigVersion`** in each file is the export schema version, not the firmware version that was on the ESC when the config was saved.
