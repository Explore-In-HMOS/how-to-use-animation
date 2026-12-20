# How to Use Animation

HarmonyOS smart watch codelab that walks through ArkUI animation APIs on a horizontal `Swiper` of eight pages: an intro list, then property animation (`.animation()`), explicit animation (`UIContext.animateTo`), rotate and scale, asymmetric `TransitionEffect`, spring curve (`curves.springMotion`), keyframe animation (`keyframeAnimateTo`) and `geometryTransition`. Each page has a title, one animated element and a button or tap target. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one entry page with eight `@Component` structs |
| SDK | HarmonyOS 5.1.0(18) compatible, 6.1.1(24) target (`build-profile.json5`) |
| Kits | ArkUI (`curves`), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_animation` |
| Tested on | Huawei Watch 5, Huawei Ultimate 2 (as named in the README), DevEco Studio Emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `AnimationCodelab` entry (`Swiper`, `loop(false)`, `DotIndicator`) and the structs `PageIntro`, `Page1PropertyAnimation` … `Page7GeometryTransition` |
| `entry/LICENSE` | Second license file inside the module (old holder name) |

## Notes

- Use `this.getUIContext().animateTo` / `keyframeAnimateTo`, not the deprecated global `animateTo`.
- Every page uses the same frame: a 70 vp header, a `layoutWeight(1)` stage and a 70 vp control row with bottom padding for the round screen. Keep that frame when adding a page, and update the "n / 7" labels and the intro list.
- Transition pages wrap the `if/else` in a `Stack` with `.clip(true)` so the slide does not draw outside the stage.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (target SDK 6.1.1(24)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch, the emulator or the Previewer. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS` in the root `LICENSE`.
