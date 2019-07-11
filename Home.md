Welcome to our DL4Fugaku-tensorflow wiki!

### ThunderX2 (oslo)
- install instructions
```
#guide: https://www.tensorflow.org/install/source#build_the_pip_package
#try to not build in NFS, bazel will warn/complain

mkdir -p /opt/jens/TF/bazel-0.25.2
cd /opt/jens/TF/bazel-0.25.2
wget https://github.com/bazelbuild/bazel/releases/download/0.25.2/bazel-0.25.2-dist.zip
unzip bazel-0.25.2-dist.zip
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.8.0/protoc-3.8.0-linux-aarch_64.zip
unzip protoc-3.8.0-linux-aarch_64.zip
PROTOC=`pwd`/bin/protoc EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
cd ../
git clone https://github.com/tensorflow/tensorflow
cd tensorflow/
#git checkout -b tx2 718503b075d7bf79f430ea9de4fdcc95ad665e7d
#apply patch https://github.com/tensorflow/tensorflow/pull/29515/commits/be25ae6ab57f972438f31626d89cc461dc0f729b
git checkout v2.0.0-beta1
yum install hdf5-devel #(adds hdf5 libaec libaec-devel)

export PATH=$PATH:`pwd`/../bazel-0.25.2/output
. /home/jens/spack/share/spack/setup-env.sh
spack install gcc@9.1.0 python@3.6.8 git@2.21.0 py-numpy@1.16.4 py-keras@2.2.4 py-setuptools@41.0.1 py-pip@19.0.3 py-wheel@0.33.1 py-pyyaml@3.13 py-scipy@1.2.1 hdf5@1.10.5 openmpi@3.1.4
spack load gcc@9.1.0
spack load git@2.21.0
spack load python@3.6.8
spack load py-numpy@1.16.4
spack load py-keras@2.2.4
spack load py-setuptools@41.0.1 /6seftli
spack load py-pip@19.0.3
spack load py-wheel@0.33.1
spack load py-pyyaml@3.13
spack load py-scipy@1.2.1
spack load hdf5@1.10.5
spack load openmpi@3.1.4
pip install -U --user six mock 'future>=0.17.1'
export PATH=$PATH:$HOME/.local/bin
cd ~/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/python-3.6.8-*/lib/python3.6/site-packages
ln -s ../../../../py-keras-2.2.4-*/lib/python3.6/site-packages/keras .
ln -s ../../../../py-keras-preprocessing-1.0.9-*/lib/python3.6/site-packages/keras_preprocessing .
ln -s ../../../../py-keras-applications-1.0.7-*/lib/python3.6/site-packages/keras_applications .
ln -s ../../../../py-numpy-1.16.4-*/lib/python3.6/site-packages/numpy .

TEST_TMPDIR=../.cache/bazel ./configure
#to reset cache: TEST_TMPDIR=../.cache/bazel bazel clean --expunge
while true; do TEST_TMPDIR=../.cache/bazel CC=gcc CXX=g++ bazel --batch build --config=numa --config=v2 --config=noaws --config=nohdfs --config=noignite --config=nokafka --config=nonccl --copt=-O3 --cxxopt=-D_GLIBCXX_USE_CXX11_ABI=0 //tensorflow/tools/pip_package:build_pip_package --local_cpu_resources=8 --local_ram_resources=$((24*1024)) --use_action_cache --verbose_failures --experimental_repository_cache_hardlinks --repository_cache=/opt/jens/.cache/bazel --disk_cache=/opt/jens/.cache/bazel && break; done

mkdir ./tmp
./bazel-bin/tensorflow/tools/pip_package/build_pip_package ./tmp/tensorflow_pkg
#./bazel-bin/tensorflow/tools/pip_package/build_pip_package --nightly_flag ./tmp/tensorflow_pkg
python3.6 -m pip install ./tmp/tensorflow_pkg/tensorflow-2.0.0b1-cp36-cp36m-linux_aarch64.whl
#python3.6 -m pip install ./tmp/tensorflow_pkg/tf_nightly-1.14.0-cp36-cp36m-linux_aarch64.whl

cd /opt/jens/TF
git clone --recursive https://github.com/undertherain/benchmarker.git
cd ./benchmarker
python3.6 -m pip install --user -r requirements.txt
sed -i -e 's#import tensorflow as tf#import tensorflow.compat.v1 as tf#g' /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/py-keras-2.2.4-25l3nnkkonchnepoekiqu5kvkg4kxvvr/lib/python3.6/site-packages/keras/backend/tensorflow_backend.py
sed -i -e '/import tensorflow.compat.v1 as tf/a tf.disable_eager_execution()' /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/py-keras-2.2.4-25l3nnkkonchnepoekiqu5kvkg4kxvvr/lib/python3.6/site-packages/keras/backend/tensorflow_backend.py
sed -i -e 's#import tensorflow as tf#import tensorflow.compat.v1 as tf#g' /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/py-keras-2.2.4-25l3nnkkonchnepoekiqu5kvkg4kxvvr/lib/python3.6/site-packages/keras/optimizers.py
#sed -i -e 's|from tensorflow.python.tools import module_util as _module_util|from tensorflow_core.python.tools import module_util as _module_util|g' ~/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/python-3.6.8-lgjfyqfpa2iowgsds6upnyoguu7vuke4/lib/python3.6/site-packages/tensorflow_core/__init__.py
```
- running benchmarker with TF
```
. /home/jens/spack/share/spack/setup-env.sh
spack install gcc@9.1.0 python@3.6.8 git@2.21.0 py-numpy@1.16.4 py-keras@2.2.4 py-setuptools@41.0.1 py-pip@19.0.3 py-wheel@0.33.1 py-pyyaml@3.13 py-scipy@1.2.1 hdf5@1.10.5 openmpi@3.1.4
spack load gcc@9.1.0
spack load git@2.21.0
spack load python@3.6.8
spack load py-numpy@1.16.4
spack load py-keras@2.2.4
spack load py-setuptools@41.0.1 /6seftli
spack load py-pip@19.0.3
spack load py-wheel@0.33.1
spack load py-pyyaml@3.13
spack load py-scipy@1.2.1
spack load hdf5@1.10.5
spack load openmpi@3.1.4
python3.6 -m benchmarker  --mode=training --framework=tensorflow --problem=resnet50 --problem_size=32 --batch_size=4
```
- baseline performance
```
python3.6 -m benchmarker  --mode=training --framework=tensorflow --problem=resnet50 --problem_size=32 --batch_size=4
Using TensorFlow backend.
Parsing Inputs...
2019-07-11 13:40:33.556452: W tensorflow/core/platform/profile_utils/cpu_utils.cc:98] Failed to find bogomips in /proc/cpuinfo; cannot determine CPU frequency
2019-07-11 13:40:33.572607: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0x25e4e3a0 executing computations on platform Host. Devices:
2019-07-11 13:40:33.572670: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): <undefined>, <undefined>
2019-07-11 13:40:33.618682: W tensorflow/compiler/jit/mark_for_compilation_pass.cc:1483] (One-time warning): Not using XLA:CPU for cluster because envvar TF_XLA_FLAGS=--tf_xla_cpu_global_jit was not set.  If you want XLA:CPU, either set that envvar, or use experimental_jit_scope to enable XLA:CPU.  To confirm that XLA is active, pass --vmodule=xla_compilation_cache=1 (as a proper command-line flag, not via TF_XLA_FLAGS) or set the envvar XLA_FLAGS=--xla_hlo_profile.
preheat
WARNING: Logging before flag parsing goes to stderr.
W0711 13:40:55.108692 281473627417728 deprecation.py:323] From /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/python-3.6.8-lgjfyqfpa2iowgsds6upnyoguu7vuke4/lib/python3.6/site-packages/tensorflow/python/ops/math_grad.py:1250: add_dispatch_support.<locals>.wrapper (from tensorflow.python.ops.array_ops) is deprecated and will be removed in a future version.
Instructions for updating:
Use tf.where in 2.0, which has the same broadcast rule as np.where
Epoch 1/1
32/32 [==============================] - 29s 897ms/step - loss: 1.6911 - acc: 0.7812
train
Epoch 1/3
32/32 [==============================] - 13s 418ms/step - loss: 1.2032 - acc: 0.7500
Epoch 2/3
32/32 [==============================] - 13s 416ms/step - loss: 0.0065 - acc: 1.0000
Epoch 3/3
32/32 [==============================] - 13s 417ms/step - loss: 0.7928 - acc: 0.8750
{
    "batch_size": 4,
    "batch_size_per_device": 4,
    "channels_first": false,
    "cnt_classes": 1000,
    "device": null,
    "framework": "tensorflow",
    "framework_full": "Keras-2.2.4/tensorflow_2.0.0-beta1",
    "gpus": [],
    "misc": null,
    "mode": "training",
    "nb_gpus": 0,
    "path_out": "./logs/training",
    "platform": {
        "cpu": {
            "brand": null,
            "cache": {
                "1": 32768,
                "2": 262144,
                "3": 33554432
            },
            "clock": null,
            "clock_max": null,
            "clock_min": null,
            "logical_cores": null,
            "physical_cores": null
        },
        "gpus": [],
        "hdds": {},
        "host": "oslo.m.gsic.titech.ac.jp",
        "os": "Linux-4.14.0-115.5.1.el7a.aarch64-aarch64-with-centos-7.6.1810-AltArch",
        "ram": {
            "total": null
        },
        "swap": null
    },
    "problem": {
        "bytes_x_train": 19267584,
        "cnt_batches_per_epoch": 8.0,
        "name": "resnet50",
        "shape_x_train": [
            32,
            224,
            224,
            3
        ],
        "size": 32
    },
    "samples_per_second": 2.3959484908161053,
    "time": 13.355879778993161,
    "time_epoch": 13.355879778993161
}
```
- playing with OMP settings
```
OMP_NUM_THREADS=$((1*16)) numactl --physcpubind="0-7,112-119" --membind=0,1 python3.6 -m benchmarker  --mode=training --framework=tensorflow --problem=resnet50 --problem_size=32 --batch_size=4
Using TensorFlow backend.
Parsing Inputs...
2019-07-11 13:55:20.774001: W tensorflow/core/platform/profile_utils/cpu_utils.cc:98] Failed to find bogomips in /proc/cpuinfo; cannot determine CPU frequency
2019-07-11 13:55:20.775051: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0x488e490 executing computations on platform Host. Devices:
2019-07-11 13:55:20.775112: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): <undefined>, <undefined>
2019-07-11 13:55:20.795186: W tensorflow/compiler/jit/mark_for_compilation_pass.cc:1483] (One-time warning): Not using XLA:CPU for cluster because envvar TF_XLA_FLAGS=--tf_xla_cpu_global_jit was not set.  If you want XLA:CPU, either set that envvar, or use experimental_jit_scope to enable XLA:CPU.  To confirm that XLA is active, pass --vmodule=xla_compilation_cache=1 (as a proper command-line flag, not via TF_XLA_FLAGS) or set the envvar XLA_FLAGS=--xla_hlo_profile.
preheat
WARNING: Logging before flag parsing goes to stderr.
W0711 13:55:41.659761 281473599368320 deprecation.py:323] From /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/python-3.6.8-lgjfyqfpa2iowgsds6upnyoguu7vuke4/lib/python3.6/site-packages/tensorflow/python/ops/math_grad.py:1250: add_dispatch_support.<locals>.wrapper (from tensorflow.python.ops.array_ops) is deprecated and will be removed in a future version.
Instructions for updating:
Use tf.where in 2.0, which has the same broadcast rule as np.where
Epoch 1/1
32/32 [==============================] - 24s 737ms/step - loss: 1.0101 - acc: 0.7812
train
Epoch 1/3
32/32 [==============================] - 8s 248ms/step - loss: 1.9185e-07 - acc: 1.0000
Epoch 2/3
32/32 [==============================] - 8s 250ms/step - loss: 0.0021 - acc: 1.0000
Epoch 3/3
32/32 [==============================] - 8s 249ms/step - loss: 0.8127 - acc: 0.8750
{
    "batch_size": 4,
    "batch_size_per_device": 4,
    "channels_first": false,
    "cnt_classes": 1000,
    "device": null,
    "framework": "tensorflow",
    "framework_full": "Keras-2.2.4/tensorflow_2.0.0-beta1",
    "gpus": [],
    "misc": null,
    "mode": "training",
    "nb_gpus": 0,
    "path_out": "./logs/training",
    "platform": {
        "cpu": {
            "brand": null,
            "cache": {
                "1": 32768,
                "2": 262144,
                "3": 33554432
            },
            "clock": null,
            "clock_max": null,
            "clock_min": null,
            "logical_cores": null,
            "physical_cores": null
        },
        "gpus": [],
        "hdds": {},
        "host": "oslo.m.gsic.titech.ac.jp",
        "os": "Linux-4.14.0-115.5.1.el7a.aarch64-aarch64-with-centos-7.6.1810-AltArch",
        "ram": {
            "total": null
        },
        "swap": null
    },
    "problem": {
        "bytes_x_train": 19267584,
        "cnt_batches_per_epoch": 8.0,
        "name": "resnet50",
        "shape_x_train": [
            32,
            224,
            224,
            3
        ],
        "size": 32
    },
    "samples_per_second": 4.010366383873714,
    "time": 7.979320824320894,
    "time_epoch": 7.979320824320894
}
```