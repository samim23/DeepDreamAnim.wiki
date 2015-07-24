For anyone interested in running Deepdream natively under Windows (without using docker) there is a comprehensive and easy guide to installing available at [ThirdEyeSqueegee.com].(http://thirdeyesqueegee.com/deepdream/2015/07/13/running-deep-dream-on-windows-with-full-cuda-acceleration/)

And an updated version (with details about installing CudNN) [here.](http://thirdeyesqueegee.com/deepdream/2015/07/19/running-googles-deep-dream-on-windows-with-or-without-cuda-the-easy-way/)

The above links detail how to run the original ipython notebook, and don't detail how to run DeepDream Animator.
In order to run deep dream animator you will need to:

1. Place the DeepDreamAnim-master director in the parent directory you install the dream.ipynb directory into.
        Basically, you should end up with the DeepDreamAnim-master directory in the same folder as Caffe.

2. You will also need to install ffmpeg, and then add ffmpeg to the path variable. This is not included in the above links as the ipython notebook does not break up videos into frames.


For optical flow, once all the above dependencies are installed, from Start>Anaconda>64bit>Anaconda Command Prompt run the following command: conda install -c https://conda.binstar.org/menpo opencv

NOTE:

If you try to run the dreamer.py using C:\deepdream\DreamAnim> python dreamer.py **--inputs** you will fail. 

You MUST use -i rather than --inputs.

Have fun!