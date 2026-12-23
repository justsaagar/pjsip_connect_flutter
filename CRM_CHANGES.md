# CRM changes to pjsip_connect_flutter

Base: stock pub.dev `pjsip_connect_flutter` **1.0.3** (the `example/` folder was dropped).
On upgrade: diff a fresh copy against this folder and re-apply the changes below.

Goal: while the CRM is visible on iOS, no CallKit banner for an incoming SIP call (the in-app
card is used). Backgrounded / locked / kill-mode push keeps CallKit.

All under `ios/pjsip_connect_flutter/Sources/`:

- `pjsip_connect_flutter/SipConnectEventHandler.swift`
  - `public static var crmHostForegroundForIncomingUi` (default `false` = show CallKit).
  - `onCallIncoming`: skip `onSipIncoming` (CallKit) when the scene is `.foregroundActive`,
    `applicationState != .background` (active or inactive), the Flutter flag is true and
    `crm.nativeHostInBackground` is false.
    Never adds a banner when `crm.voipPushCallKitActive` is set (kill-mode VoIP push).
    UserDefaults keys are written by the host `AppDelegate.swift`.
- `pjsip_connect_flutter/SipConnectFlutterPlugin.swift`
  - `Crm_SetHostForeground` (`{foreground: bool}`) sets the flag above.
  - `Crm_ActivatePjsipAudio` calls `forceActivateInAppAudioSession()`.
- `pjsip_connect_flutter/SipConnectCxProvider.swift`
  - `forceActivateInAppAudioSession()`.
  - `manualActivateAudioSession()` no longer requires PushKit.
  - `manualDeactivateAudioSession()` also requires no live PJSIP call audio
    (`hasConnectedCallAudio`), because in-app calls are not in `_callsList`.
- `SipCoreModule/SipCoreModule.mm` + `include/SipCoreModule.h`
  - `activateSession:` re-links every live call to the sound device; new `hasConnectedCallAudio`.
- `Crm_DismissCallKitUi` (`{callId}`): removes the CallKit banner of a still-ringing incoming call
  without rejecting the SIP call (`SipConnectCxProvider.dismissCallKitUiKeepingSip`). Used when the
  app returns to the foreground while a call that was already reported to CallKit is ringing.

SIP account / engine lifecycle (iOS crash from account-slot exhaustion, Android
hot-restart SIGSEGV):

- `SipCoreModule.mm` / `SipCore.kt`
  - `accountAdd` reuses an existing account with the same extension+server instead
    of allocating a new PJSIP slot (`PJSUA_MAX_ACC` is 8).
  - `accountDelete` and teardown call pjsua2 `shutdown()` (`pjsua_acc_del`) before
    destroying the wrapper object.
  - `unInitialize` hangs up calls, deletes buddies, shuts down accounts, then
    `libDestroy`. Callbacks no-op while shutting down.
- Android `SipConnectFlutterPlugin.onDetachedFromEngine` no longer destroys the
  SIP engine (hot restart). Explicit `Module_UnInitialize` still does.
