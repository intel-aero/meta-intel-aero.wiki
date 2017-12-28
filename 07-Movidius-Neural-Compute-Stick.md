# [Introduction](#introduction)

Intel Movidius recently released the Neural Compute Stick.
The Movidius Neural Compute Stick (NCS) is a tiny fanless deep learning device that you can use to learn AI programming at the edge. NCS is powered by the same low power high performance Movidius Vision Processing Unit (VPU) that can be found in millions of smart security cameras, gesture controlled drones, industrial machine vision equipment, and more. A VPU is not a GPU, it is highly optimized for AI tasks.

In the drone world, Movidius is used to provide AI capabilities to the [DJI Phantom 4](https://www.youtube.com/watch?v=hX0UELNRR1I) and [DJI Spark](https://newsroom.intel.com/news/intel-movidius-myriad-2-vpu-enables-advanced-computer-vision-deep-learning-features-ultra-compact-dji-spark-drone/).

You can [buy it online today](https://developer.movidius.com/buy).

## [Installation](#installation)

Plug the NCS to Intel Aero with a USB2-OTG cable (NOT a USB3-OTG).
The USB2-OTG cables included in the Intel Aero Compute Board box works.

```
sudo apt install git
mkdir -p ~/workspace
cd ~/workspace
git clone https://github.com/movidius/ncsdk.git
cd ~/workspace/ncsdk
make install
make examples
```

You should see an output like:
```
...
USB: Transferring Data...
Time to Execute :  123.84  ms
USB: Myriad Execution Finished
Time to Execute :  103.19  ms
USB: Myriad Execution Finished
USB: Myriad Connection Closing.
USB: Myriad Connection Closed.
...
```

If you use the wrong cable, you may see errors such as:
```
USB: Transferring Data...
Traceback (most recent call last):
  File "/usr/local/bin/mvNCProfile", line 121, in <module>
    profile_net(args.network, args.inputnode, args.outputnode, args.nshaves, args.inputsize, args.weights, args.device_no)
  File "/usr/local/bin/mvNCProfile", line 111, in profile_net
    timings, myriad_output = run_myriad(graph_file, args, file_gen=False)
  File "/usr/local/bin/ncsdk/Controllers/MiscIO.py", line 136, in run_myriad
    graph = device.AllocateGraph(blob_file)
  File "/usr/local/lib/python3.5/dist-packages/mvnc/mvncapi.py", line 201, in AllocateGraph
    raise Exception(Status(status))
Exception: mvncStatus.ERROR
```
or
```
[Error 7] Toolkit Error: USB Failure. Code: Error opening device
```
You can browse code samples from `~/workspace/ncsdk/examples/apps`

For python samples, see the [python page](04-Autonomous-drone-programming-in-Python#deep-learning-with-intel-movidius-ncs)
