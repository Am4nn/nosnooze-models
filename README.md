# nosnooze-models

Optional model files for [NoSnooze](https://github.com/Am4nn/nosnooze). The app downloads them once, on request, from this repo's releases and checks each file's SHA-256 before using it.

## yolo11n-pose.onnx

Person and body-point detection that is harder to fool than the app's built-in tracker. In a bedroom, the built-in one can mistake an empty chair or a rumpled blanket for a person.

- **Source:** the official [Ultralytics YOLO11](https://github.com/ultralytics/ultralytics) `yolo11n-pose.pt` weights, exported unchanged to ONNX (see the release notes for the exact command and the SHA-256).
- **Licence:** AGPL-3.0, the same as Ultralytics YOLO11. See [LICENSE](LICENSE).
- **Use in NoSnooze:** Camera setup → Check → "Download YOLO11". Without it, the app uses its built-in tracker.

NoSnooze itself is MIT-licensed and contains no Ultralytics code or weights.
