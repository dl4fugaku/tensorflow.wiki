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
OMP_NUM_THREADS=$((1*16)) numactl --physcpubind="0-7,112-119" --membind=0,1 python3.6 -m benchmarker  --mode=training --framework=tensorflow --problem=resnet50 --problem_size=32 --batch_size=4
```
- baseline performance
```
Using TensorFlow backend.
Parsing Inputs...
2019-07-11 13:27:44.989013: W tensorflow/core/platform/profile_utils/cpu_utils.cc:98] Failed to find bogomips in /proc/cpuinfo; cannot determine CPU frequency
2019-07-11 13:27:44.990140: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0xd14d690 executing computations on platform Host. Devices:
2019-07-11 13:27:44.990203: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): <undefined>, <undefined>
2019-07-11 13:27:45.014801: W tensorflow/compiler/jit/mark_for_compilation_pass.cc:1483] (One-time warning): Not using XLA:CPU for cluster because envvar TF_XLA_FLAGS=--tf_xla_cpu_global_jit was not set.  If you want XLA:CPU, either set that envvar, or use experimental_jit_scope to enable XLA:CPU.  To confirm that XLA is active, pass --vmodule=xla_compilation_cache=1 (as a proper command-line flag, not via TF_XLA_FLAGS) or set the envvar XLA_FLAGS=--xla_hlo_profile.
preheat
WARNING: Logging before flag parsing goes to stderr.
W0711 13:28:06.123369 281473547660416 deprecation.py:323] From /home/jens/spack/opt/spack/linux-centos7-aarch64/gcc-4.8.5/python-3.6.8-lgjfyqfpa2iowgsds6upnyoguu7vuke4/lib/python3.6/site-packages/tensorflow/python/ops/math_grad.py:1250: add_dispatch_support.<locals>.wrapper (from tensorflow.python.ops.array_ops) is deprecated and will be removed in a future version.
Instructions for updating:
Use tf.where in 2.0, which has the same broadcast rule as np.where
Epoch 1/1
32/32 [==============================] - 24s 746ms/step - loss: 1.2576 - acc: 0.8750
train
Epoch 1/3
32/32 [==============================] - 8s 250ms/step - loss: 1.1921e-07 - acc: 1.0000
Epoch 2/3
32/32 [==============================] - 8s 251ms/step - loss: 1.1921e-07 - acc: 1.0000
Epoch 3/3
32/32 [==============================] - 8s 248ms/step - loss: 2.9058e-06 - acc: 1.0000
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
    "samples_per_second": 4.003641261345829,
    "time": 7.992724100671087,
    "time_epoch": 7.992724100671087
}
```