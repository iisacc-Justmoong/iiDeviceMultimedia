# Native hardware I/O

iiDeviceMultimedia 0.2.0 owns USB/HID, BLE, PCM and UMP contracts independently
of Core. Headers are `<iiDeviceMultimedia/IO/Hardware.h>`,
`<iiDeviceMultimedia/IO/Protocols.h>` and `<iiDeviceMultimedia/IO/Result.h>`.
Types/errors use `ii::device` / `ii::device::protocol`. See
[independence, application composition and migration](independence.md).

`Hardware` connects native discovery, topology, control and media I/O to the
host's explicit `poll()` calls. Public records are final; native handles,
Objective-C/WinRT objects and platform implementations stay private. No Core,
Qt, borrowed scheduler or application runtime is required.

## Standards and scope

USB setup packets use the standard eight-byte little-endian control request format. `usb_control` supports standard, class and vendor requests through the OS USB host API. `usb_device_descriptor` decodes the standard device descriptor. Opening an endpoint does not detach a kernel driver or seize a device. Isochronous and bulk USB stream APIs are outside this version.

HID uses [USB-IF HID 1.11 and HID Usage Tables 1.7](https://www.usb.org/hid), current when checked on 2026-10-06. The report descriptor parser supports short items, bounded global push/pop, usage pages/ranges, report IDs, collection nesting, input/output/feature fields, constants, arrays and signed packed values. Long items and unknown usages remain uninterpreted. The layout preserves numeric usage IDs rather than a fixed list of known products. `HIDLayout::decode/encode` uses actual bit widths and checks truncation, numeric ranges and duplicate assignments. Descriptor limits are 64 nesting levels, 65,536 bits per report and a caller-specified field cap (4,096 by default). Physical units, resolution scaling and named controls remain consumers' responsibilities.

Bluetooth support is **Bluetooth LE central/GATT**: filtered service scanning, connection, characteristic read/write and notification subscription. UUIDs accept 16-, 32- and canonical 128-bit forms and are normalized to 128-bit text in events. The parser includes advertising AD length/type/value records (unknown types are preserved) and the standard Heart Rate Measurement characteristic. Bluetooth Classic RFCOMM, pairing UI, peripheral/server mode and arbitrary vendor profile semantics are outside this API. The relevant OS contracts are [CoreBluetooth](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager), [BlueZ GATT](https://bluez.readthedocs.io/en/latest/gatt-api/) and [Windows GATT](https://learn.microsoft.com/en-us/windows/uwp/devices-sensors/gatt-client).

Audio transfers interleaved float32 PCM, normally at 48 kHz, with explicit channel count and frame capacity. `audio_write` returns **samples**, not frames or bytes, and accepts partial writes. Capture events carry `samples`. `pcm_s16le` converts signed 16-bit little-endian PCM with finite-value validation and saturation. It does not implement synthesis, effects, file codecs or an audio mixing graph. Linux uses [ALSA PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html), including a configured PipeWire ALSA plugin when the host chooses one; this is not a native PipeWire graph client.

MIDI transports native-endian 32-bit [Universal MIDI Packets](https://midi.org/midi-2-0) of one to four words. The framing decoder preserves message type and group, and the note decoder handles MIDI 1.0 and 2.0 notes. `MIDI1Decoder` supports incremental running status, interleaved realtime, bounded SysEx, status interruption and reset after malformed input. Reserved realtime bytes are ignored. `midi1_ump` converts individual channel/system messages; it does not segment SysEx byte streams into UMP. Native UMP transport passes SysEx7/SysEx8 and other well-framed packets unchanged; interpretation of their manufacturer payload is up to the consumer. Timestamp scheduling, MIDI-CI, property exchange and protocol negotiation are outside this version.

## Platform backends

- Platform: macOS; USB/HID and topology: IOUSBHost control, IOHIDDevice reports/descriptor; IOKit matching/removal notifications; Bluetooth LE: CoreBluetooth central, asynchronous service/characteristic discovery; Audio: AudioQueue float32, CoreAudio device IDs and device-change notifications; MIDI: CoreMIDI protocol 2.0 receive/send, topology notifications, virtual source/destination
- Platform: Linux; USB/HID and topology: libudev enumeration/monitor, usbfs control, hidraw descriptor/input/output/feature ioctls; Bluetooth LE: BlueZ system D-Bus ObjectManager, discovery filters, GATT and property notifications; Audio: ALSA PCM nonblocking read/write, udev sound topology; MIDI: ALSA UMP sequencer, announcements and virtual ports
- Platform: Windows; USB/HID and topology: SetupAPI device interfaces, Configuration Manager notifications, WinUSB control, overlapped HID input and HidD reports; Bluetooth LE: C++/WinRT BLE advertisement watcher and GATT; Audio: WASAPI shared-mode float32, MMDevice IDs and device watcher; MIDI: `Windows.Devices.Midi2` UMP when projections/service exist; otherwise deployed WinRT MIDI 1.0 ports
- Platform: iOS; USB/HID and topology: Generic USB host and raw HID APIs unavailable; Bluetooth LE: CoreBluetooth; Audio: AudioQueue on the default session route; route-change notifications; MIDI: CoreMIDI UMP and virtual endpoints
- Platform: Android / WASM; USB/HID and topology: No Hardware device-family backend in this version; Bluetooth LE: unsupported; Audio: unsupported; MIDI: unsupported

The Android/WASM limitation applies to `Hardware`; Core Channel file/serial I/O remains a separate optional contract. Protocol parsers and bounded dispatch state are portable and build on these targets. A browser WebUSB/WebHID/WebBluetooth/WebAudio/WebMIDI permission bridge and Android USB/Bluetooth/AAudio/AMidi host integration have not been implemented. An unsupported operation returns `ErrorCode::unsupported` rather than simulated device data.

`hardware_capabilities()` reports compiled API support, not the presence of a controller, service, driver or permission. Enumeration may return an empty list or an availability error. IDs are OS-local endpoint identities and must not be assumed portable across computers. BLE discovery additions are radio observations; disappearance from scan results does not prove physical unplugging. Connection loss is a separate event. `watch(bluetooth)` is invalid: start a scan with explicit service UUID filters instead.

### Build and host requirements

Linux requires development/runtime libudev, libdbus-1 and ALSA **1.2.10 or later**. UMP sequencer support requires a compatible kernel (introduced in Linux 6.5); see [kernel MIDI 2.0 documentation](https://docs.kernel.org/sound/designs/midi-2.0.html). The installed CMake package propagates these dependencies for static consumers. Hardware access follows udev permissions and BlueZ D-Bus policy. HID ioctl sizes above 16,383 bytes are rejected to avoid encoding size overflow.

Windows requires Windows SDK C++/WinRT headers. Native UMP is compiled when `winrt/Windows.Devices.Midi2.h` and its enumeration projections are available, and demands a running/available Windows MIDI Service through `MidiApi::EnsureServiceAvailable()`. Without these new SDK projections, the deployed `Windows.Devices.Midi` API supplies MIDI 1.0 input/output and DeviceWatcher hotplug. `hardware_capabilities().midi` remains true and `midi2` is false. MIDI 1.0 channel/system packets in group zero round-trip through the byte transport. Other groups, MIDI 2.0 packets and SysEx UMP segmentation are rejected rather than silently downconverted. The optional MIDI 2.0 path and the MIDI 1.0 path are explicit compiled capabilities; neither uses WinMM. The new in-box API rollout has platform/version requirements; availability must be verified on the target machine. See the [official SDK overview](https://microsoft.github.io/MIDI/sdk-overview/) and [current Microsoft C++ sample](https://github.com/microsoft/MIDI/blob/main/samples/cpp-winrt/static-enum-endpoints/main_static_enum_endpoints.cpp). Windows virtual MIDI creation is unsupported in this version.

For WinUSB, the device must expose an interface bound to the WinUSB driver. Physical USB enumeration by itself does not imply that its returned physical device path supports `WinUsb_Initialize`. Set `HardwareOptions::usb_interface_guids` to the canonical GUIDs exposed by that driver's INF/descriptor; enumeration and hotplug then include those functional interface paths. This follows the [official WinUSB contract](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/using-winusb-api-to-communicate-with-a-usb-device). Windows provides HID parsed capabilities but no raw report-descriptor retrieval through HidD, so `hid_descriptor` is unsupported there; supplied descriptors still work with the common parser. Feature/input reads and feature/output writes are supported, subject to native driver permissions.

Apple hosts declare `NSBluetoothAlwaysUsageDescription` before scanning and `NSMicrophoneUsageDescription` before capture. Missing usage descriptions return `permission_denied` before starting the corresponding service. The host handles OS consent and applicable sandbox entitlements. macOS HID may require Input Monitoring permission. iOS hosts configure and activate their `AVAudioSession`; the SDK does not replace the application's category/route policy. No permissions are bypassed by enumeration or opening.

## Delivery, capacity and removal

Native callbacks copy/enqueue data. The host calls `poll()` to serialize native
collection with commands, then deliver at most `dispatch_batch` events on its
calling thread. Zero deliveries is a successful poll. The host owns cadence;
no automatic timer slot, generic worker pool or implicit event loop is created.
The previous `dispatch_interval` scheduling option is removed. Core applications
can schedule the call from their own EventLoop timer as shown in
[independence.md](independence.md). Reentrant or concurrent polling returns busy.
A throwing handler consumes one dispatch slot and increments the drop count.
Delivery continues within the current batch.

`HardwareOptions` bounds queued events, active endpoints, total dynamic payload per event, dispatch batch. The default event/endpoint cap is 256 and per-event dynamic payload is 65,536 bytes, including bytes, PCM samples, UMP records and strings. Full/oversized events are dropped and counted in `HardwareStats::dropped`. Events admitted to the queue preserve FIFO order; topology events can also be dropped, so consumers reconcile with enumeration after overflow. BlueZ in-flight requests are bounded by the event cap. Returned enumeration vectors are snapshots and are not charged to the event queue.

Apple native command/collector/destructor entry points and the private MIDI worker own autorelease pools, so command-line and C++ worker hosts do not leak temporary Foundation objects through a missing GUI pool. Apple audio callbacks use preallocated single-producer/single-consumer rings and AudioQueue buffers. They neither allocate nor lock to transfer samples. Overrun is reported from the collector; output starvation emits silence. Other native callback families may allocate bounded payload copies and use the queue mutex. The host poll dispatcher is separate from the audio realtime thread. Linux and Windows use nonblocking PCM pumps/available-buffer writes. ALSA buffer capacity/latency is negotiated by the OS; `queued_frames` is a requested capacity, not an exact guarantee on all drivers.

The pure parser `midi1_message` rejects group loss, invalid data bits, and MIDI 2.0 downconversion when converting UMP for a byte-only port. Commands are serialized per hub and return typed errors. USB controls have an explicit 1–60,000 ms deadline. Native control calls and some OS enumeration/GATT calls can block; submit them to a host worker when the host requires responsive GUI/game dispatch. Windows media/WinRT commands require a host-initialized MTA caller and return `busy` from an STA or an uninitialized thread. The host keeps COM initialized until it has closed all hubs and released their media references, and closes those references from an initialized MTA. The SDK does not initialize/uninitialize COM around an individual call while retaining references beyond it. Already-running native calls are not preempted by a host scheduler budget.

`close(endpoint)` succeeds only between active polls; otherwise it returns
busy without modifying the endpoint. Successful close releases native resources,
drops stale endpoint events and returns quota. Own-callback hub close returns
busy without stopping admission. Foreign hub close during active polling stops
new commands/events/polls and returns busy without waiting on another dispatcher.
After the current handler and external driver retire, the owner retries close;
remaining queued handlers are suppressed. Successful close joins native work and
retires queued data/handler captures outside locks before returning. Repeated
successful close is idempotent; overlapping cleanup returns busy. See
[independence.md](independence.md) for the complete lifetime contract. Destroying
a hub from its handler, while close is busy, or while another caller still uses
it violates object lifetime and terminates.

OS disconnect/stop commands can complete asynchronously (notably BLE); a successful local close proves the SDK has released its own endpoint and dispatch state, not that a remote peripheral has already observed the disconnect. CoreMIDI topology notifications use a private CFRunLoop on an owned `std::thread`, shared by active MIDI hubs and stopped/joined when the last hub closes. This allows headless host execution without pumping a GUI run loop. CoreMIDI may retain its original process notification context after all clients close, so watched MIDI topology also reconciles native enumeration every 100 ms. Notifications trigger an earlier scan; periodic reconciliation preserves addition/removal after complete pump recreation. Timing still depends on host pumping and native call duration. A host that initialized CoreMIDI earlier must keep its own original native notification run loop alive. Removing a MIDI virtual endpoint removes it from OS enumeration. Shared OS devices, pairing records, external storage and process allocator pages are not owned by this hub. Memory wiping and immediate RSS reduction are not removal guarantees.

CoreMIDI 실행 루프는 반복적인 시간 제한 대신 시스템 알림을 기다린다. 마지막
소유자가 닫히면 신호를 보존하는 실행 루프 소스로 대기를 깨우고 스레드가
종료될 때까지 기다린다. 이는 위에서 설명한 토폴로지 알림 누락 복구 주기와는
별개이다.

## Usage and verification

```cpp
#include <iiDeviceMultimedia/IO/Hardware.h>
ii::device::Hardware hardware( [](ii::device::HardwareEvent event) {
    if (!event.midi.empty()) {
        auto note = ii::device::protocol::note(event.midi.front());
        if (note) { /* consume only the required fields */ }
    }
});
auto inputs = hardware.enumerate(ii::device::DeviceKind::midi_input);
if (inputs && !inputs->empty()) {
    auto endpoint = hardware.open_midi(inputs->front().id);
    // Pump hardware.poll(), then close the endpoint between polls.
}
```

`examples/hardware.cpp` performs read-only inventory without starting a scan or microphone. `tests/protocols.cpp` covers binary formats and malformed input. `tests/hardware_state.cpp` covers combined payload/capacity, stale callbacks, active-delivery quiescence, quota reuse and concurrent audio-ring order. `tests/hardware.cpp` checks public validation and available native enumeration; on macOS it creates a CoreMIDI destination, observes addition, sends MIDI 2.0 UMP through the OS, receives it through host polling, observes removal, and repeatedly reuses endpoint capacity. The test also closes every MIDI hub, recreates the native notification pump, receives another OS-routed message, and checks addition/removal again. Installed consumers repeat public protocol/hardware contracts. Source/build, native execution, cross-compilation and physical-device evidence are recorded separately in [validation.md](validation.md).

The inventory example is excluded from the default build. Configure with `-DIIDEVICEMULTIMEDIA_BUILD_EXAMPLES=ON` to build it explicitly; registered tests remain controlled by `BUILD_TESTING`. The example target policy is checked for Ninja and Makefile generators.

## 전달 실패의 집계

`poll()`의 성공값은 실제로 전달을 마친 이벤트 수이다. 핸들러가 예외를 던진 입력은 `HardwareStats::dropped`에 포함한다. 실패한 입력을 자동으로 다시 호출하지 않으므로 후속 입력과 분리된다. 수집 단계 자체가 실패하면 `system_error`를 반환하고 진행 중인 폴링 상태를 정리한다. 호스트는 다음 주기에 다시 폴링할 수 있다.

---
수정: Codex (GPT-6) · 2026-12-26 00:09 KST · 장치 이벤트 처리와 수집 오류의 집계 및 재시도 계약을 바로잡는다.

## 작성·변경 기록

- 변경: Codex | 2026-12-26T00:09:13+09:00 | 장치 이벤트 처리와 수집 오류의 집계 및 재시도 계약을 바로잡는다.
