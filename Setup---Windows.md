MxNetLib is a C# binding for the MxNet library. The setup is easy.

Please download the latest build, https://github.com/yajiedesign/mxnet/releases/tag/20190509
Please download CPU if you don't have CUDA installed. Otherwise, download the CUDA specific package. 

1) Download the https://github.com/yajiedesign/mxnet/releases/download/weekly_binary_build_v2/prebuildbase_win10_x64_vc14_v2.7z
2) Extract the prebuildbase_win10_x64_vc14_v2.7z to a folder, for eg. C:\MxNet
3) Download the MxNet build: https://github.com/yajiedesign/mxnet/releases/tag/20190509. Check for the latest build which keeps updating under release.
4) Extract and copy the content to the C:\MxNet folder.
5) Go to Environment Variables and add an entry to the Path pointing C:\MxNet\Build and C:\MxNet\3rdparty\bin

Restart visual studio to pick the latest environment variables.

