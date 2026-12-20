# How to Build Keyboard Switcher

HarmonyOS smart watch codelab for IME Kit: lists installed input methods as preview cards (QWERTY, handwriting, voice, T9), switches the active input method on tap with `inputMethod.switchInputMethod`, opens the system `InputMethodListDialog`, and shows or hides the soft keyboard for a `TextInput` through `InputMethodController`. When the IME APIs fail (for example in the simulator) the list falls back to four demo entries. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | IME Kit (`inputMethod`, `InputMethodListDialog`), ArkUI (`promptAction`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.CONNECT_IME_ABILITY` (reason `ime_permission_reason`, `inuse`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Show/Hide keyboard buttons, `SystemDialogButton`, `IMESwitcherList`, a `TextInput` |
| `entry/src/main/ets/services/IMEManagerService.ets` | Singleton: `getAvailableIMEs`, `switchIME` with toasts, `getCurrentIME`, `getDemoIMEs` |
| `entry/src/main/ets/components/IMESwitcherList.ets` | Loads `getInputMethods(true)`, maps names to preview types, switches on select and reloads |
| `entry/src/main/ets/components/IMEPreviewCard.ets` | One card per IME with current-IME highlight |
| `entry/src/main/ets/components/SystemDialogButton.ets` | `CustomDialogController` wrapping `InputMethodListDialog` |
| `entry/src/main/ets/model/IMEModel.ets` | `IMEModel`, `PreviewType` |
| `entry/src/main/ets/common/Constants.ets` | Empty |

## Before it runs

- Switching needs a signed build on a physical watch; in the simulator the list shows demo entries.
- `showTextInput()`/`hideTextInput()` may need a focused text field on some API levels; focus the `TextInput` first.
- Demo entries have no matching `InputMethodProperty`, so tapping them does nothing.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
