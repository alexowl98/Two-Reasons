# Two Reasons 1.0.7

Body physics mod for Crimson Desert, including the 1.0.7 graphics overlay
compatibility update. Includes Realistic, Exaggerated, Sexualized and OnlyASI
release packaging. All editions share the same runtime binary.

## Build

Install Visual Studio 2022 with Desktop development with C++ and Windows SDK,
and Python 3. Open an x64 Native Tools Command Prompt, change to this folder
and run build.cmd. Four release archives are written to dist/.

source/ contains physics, contacts, Native Transport, UI and dependency code.
packages/ contains the original release presets. Retain existing user settings
when updating an installation. The OnlyASI edition contains no preset.

Game bindings are version-specific. Building does not establish compatibility
with a different game executable or graphics configuration.

See LICENSE.txt for community continuation permission. Third-party notices
and licenses are retained in THIRD_PARTY_NOTICES.txt and LICENSES/.
