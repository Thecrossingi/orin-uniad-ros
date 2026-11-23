# 引擎构建命令记录（TensorRT 8.5.0.2, trtexec）

在 `~/liruozhan/toOrinV2/` 下执行。完整构建日志见本机备份 datasets_meta.tar。

## uniad_tiny_fp16.engine
```bash
/usr/src/tensorrt/bin/trtexec
  --onnx=./onnx/uniad_tiny_imgx0.25_cp.noaten_simp.onnx
  --saveEngine=uniad_tiny_fp16.engine
  --plugins=./DL4AGX_min/uniad-trt/inference_app/enqueueV2/build/libuniad_plugin.so
  --minShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --optShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --maxShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --buildOnly
  --verbose
  --fp16
```

## uniad_tiny_fp32.engine
```bash
/usr/src/tensorrt/bin/trtexec
  --onnx=./onnx/uniad_tiny_imgx0.25_cp.noaten_simp.onnx
  --saveEngine=uniad_tiny_fp32.engine
  --plugins=./DL4AGX_min/uniad-trt/inference_app/enqueueV2/build/libuniad_plugin.so
  --minShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --optShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --maxShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --buildOnly
  --verbose
```

## uniad_tiny_int8_cnn.engine
```bash
/usr/src/tensorrt/bin/trtexec
  --onnx=./onnx/uniad_tiny_imgx0.25_cp.noaten.int8_qdq_cnn.onnx
  --saveEngine=uniad_tiny_int8_cnn_fp16.engine
  --plugins=./DL4AGX_min/uniad-trt/inference_app/enqueueV2/build/libuniad_plugin.so
  --minShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --optShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --maxShapes=prev_track_intances0:1150x512,prev_track_intances1:1150x3,prev_track_intances3:1150,prev_track_intances4:1150,prev_track_intances5:1150,prev_track_intances6:1150,prev_track_intances8:1150,prev_track_intances9:1150x10,prev_track_intances11:1150x4x256,prev_track_intances12:1150x4,prev_track_intances13:1150
  --buildOnly
  --verbose
  --int8
  --fp16
```

## uniad_tiny_fp16_n901.engine
```bash
/usr/src/tensorrt/bin/trtexec
  --onnx=./onnx/uniad_tiny_imgx0.25_cp.noaten_simp.onnx
  --saveEngine=uniad_tiny_fp16_n901.engine
  --plugins=./DL4AGX_min/uniad-trt/inference_app/enqueueV2/build/libuniad_plugin.so
  --minShapes=prev_track_intances0:901x512,prev_track_intances1:901x3,prev_track_intances3:901,prev_track_intances4:901,prev_track_intances5:901,prev_track_intances6:901,prev_track_intances8:901,prev_track_intances9:901x10,prev_track_intances11:901x4x256,prev_track_intances12:901x4,prev_track_intances13:901
  --optShapes=prev_track_intances0:901x512,prev_track_intances1:901x3,prev_track_intances3:901,prev_track_intances4:901,prev_track_intances5:901,prev_track_intances6:901,prev_track_intances8:901,prev_track_intances9:901x10,prev_track_intances11:901x4x256,prev_track_intances12:901x4,prev_track_intances13:901
  --maxShapes=prev_track_intances0:901x512,prev_track_intances1:901x3,prev_track_intances3:901,prev_track_intances4:901,prev_track_intances5:901,prev_track_intances6:901,prev_track_intances8:901,prev_track_intances9:901x10,prev_track_intances11:901x4x256,prev_track_intances12:901x4,prev_track_intances13:901
  --buildOnly
  --verbose
  --fp16
```
