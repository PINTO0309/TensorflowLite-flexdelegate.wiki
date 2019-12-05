**https://stackoverflow.com/questions/53228969/unable-to-test-and-deploy-a-deeplabv3-mobilenetv2-tensorflow-lite-segmentation-m**  

**[Android端末向けDeepLab用モデルのエクスポート](https://qiita.com/j_catfish/items/b5cc4406c686e6852e03)**  

```bash
$ sudo bazel run tflite_convert -- \
--graph_def_file=${HOME}/Downloads/deeplab_mnv3_small_cityscapes_trainfine_2019_11_15/deeplab_mnv3_small_cityscapes_trainfine/frozen_inference_graph.pb \
--output_file=${HOME}/Downloads/deeplab_mnv3_small_cityscapes_trainfine_2019_11_15/deeplab_mnv3_small_cityscapes_trainfine/deeplab_mnv3_small_cityscapes_trainfine.tflite \
--input_arrays=ImageTensor \
--input_shape=1,1025,2049,3 \
--inference_type=FLOAT \
--inference_input_type=QUANTIZED_UINT8 \
--std_dev_values=127.5 \
--mean_values=127.5 \
--output_arrays=SemanticPredictions
```

```bash
sudo bazel run \
tflite_convert -- \
--graph_def_file=${HOME}/Downloads/deeplab_mnv3_small_cityscapes_trainfine_2019_11_15/deeplab_mnv3_small_cityscapes_trainfine/frozen_inference_graph.pb \
--output_file=${HOME}/Downloads/deeplab_mnv3_small_cityscapes_trainfine_2019_11_15/deeplab_mnv3_small_cityscapes_trainfine/deeplab_mnv3_small_cityscapes_trainfine.tflite \
--input_arrays=ImageTensor \
--input_shape=1,1025,2049,3 \
--inference_type=FLOAT \
--inference_input_type=QUANTIZED_UINT8 \
--std_dev_values=127.5 \
--mean_values=127.5 \
--change_concat_input_ranges=true \
--output_arrays=SemanticPredictions
```

```bash
$ sudo bazel run \
-c opt \
tensorflow/lite/tools/benchmark:benchmark_model -- \
--graph=${HOME}/Downloads/deeplab_mnv3_small_cityscapes_trainfine_2019_11_15/deeplab_mnv3_small_cityscapes_trainfine/deeplab_mnv3_small_cityscapes_trainfine.tflite
```