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
- baseline performance