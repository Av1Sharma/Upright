# Upright

Release coming soon. Upright was built to help people notice when their posture changes during long stretches at a desk. It uses your Mac’s camera and, optionally, compatible AirPods to compare your position with a baseline you set while sitting comfortably upright.

Upright runs on macOS 14 or later. Camera images are processed locally and are never saved. After a posture change lasts four seconds, the app updates its status and can send a notification.

## Getting started

1. Install the Swift command-line tools.
2. Run `./build-app.sh` and open `Upright.app`.
3. Find Upright in the menu bar and grant camera access.
4. Sit with your face and shoulders visible, then select **Calibrate**.
5. Optionally, connect compatible AirPods and grant motion access when prompted.

Use the menu bar icon to view the camera, recalibrate, open the detailed window, or quit. Closing the window keeps monitoring active.

## How it works

Upright tracks facial and shoulder landmarks using PoseNet, with Apple Vision as a fallback. It compares those landmarks—and optional AirPods motion data—to your calibrated position.

The current thresholds are **experimental** and have not been validated as posture measurements. Camera angle, distance, lighting, head rotation, and looking down can affect the results. A front-facing camera cannot reliably measure spine curvature or forward head movement. Recalibrate after changing your position, camera angle, or headphones.

## Notifications

After your first successful calibration, Upright asks for notification permission. If allowed, it sends one local notification when a change lasts four seconds, even when the detailed window is closed.

To receive another alert, return near your baseline for at least four seconds before changing position again. Recalibrating resets alerts without sending one. Notifications contain no camera images.

If you deny permission, the in-app status still works. You can change permission later in **System Settings → Notifications → Upright**. Focus and macOS notification settings may silence or delay alerts.

## Tracking details

Open **Tracking details** to see the detector’s status and measurements. Turn on **Landmarks** above the camera preview to show detected facial and shoulder points.

The app displays two experimental measurements relative to your most recent calibration:

- **Head / shoulder height:** Nose-to-shoulder distance compared with shoulder width.
- **Eye / shoulder width:** Eye spacing compared with shoulder width. This requires both eyes to be visible and does not affect the current posture classification.

## Testing

Run `./test.sh` to check posture confirmation, notification behavior, pose features, and landmark layout. Run `./build-app.sh` to build and sign the app.

For a manual notification test, reopen the app, calibrate, and hold a changed position for four seconds. You should receive one alert. Return near baseline for four seconds, then change position again to test rearming.

## Comparing shoulder detectors

Run `./build-comparison.sh`, then open `Shoulder Comparison.app`. This requires Node.js, npm, and internet access to download the PoseNet model at startup.

Click **Compare current frame** to view Apple Vision and PoseNet shoulder landmarks side by side. Camera frames are analyzed locally and are not saved or sent to the model host. Confidence scores are not accuracy measurements and should not be compared directly between models.

## What’s next

Before release, Upright needs testing with consented, labeled examples across different users, lighting conditions, poses, and camera positions. Future work also includes improving calibration and reconnection handling, tuning the detection rules, and adding automated sensor integration tests.
