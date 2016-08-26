Welcome to the GPU-STREAM wiki!

Please cite GPU-STREAM via this reference:
> Deakin T, Price J, Martineau M, McIntosh-Smith S. GPU-STREAM v2.0: Benchmarking the achievable memory bandwidth of many-core processors across diverse parallel programming models. 2016. Paper presented at P^3MA Workshop at ISC High Performance, Frankfurt, Germany.

You can also view the [Poster and Extended Abstract](http://sc15.supercomputing.org/sites/all/themes/SC15images/tech_poster/tech_poster_pages/post150.html) on GPU-STREAM presented at SC'15. 

> Deakin T, McIntosh-Smith S. GPU-STREAM: Benchmarking the achievable memory bandwidth of Graphics Processing Units. 2015. Poster session presented at IEEE/ACM SuperComputing, Austin, United States.

# Building
Just run `make`. This will build the OpenCL version, and if you have CUDA (>= v6.5) installed also the CUDA version.

You can change the default C++ compiler used by building as `make CXX=c++`

# Running
To see the available options when running the benchmark, execute `./gpu-stream-ocl --help`

In summary:
* `--help` (`-h`) Lists these options

* `--list` List the available OpenCL/CUDA devices

* `--device INDEX` Select the device to run the benchmark on

* `--arraysize SIZE` (`-s`) Use SIZE elements in array instead of the default 50 million

* `--numtimes NUM` (`-n`) Run the test NUM times. NUM >= 2 as first result is ignored for warm-up

* `--float` Use single precision floating point data types rather than double precision

# Submitting results

We welcome the submission of results on your hardware.

When submitting results, please save the output of the benchmark to a .txt file:
`./gpu-stream-ocl > vendor-device.txt`

To submit results either:

1. [Open a pull request](https://github.com/UoB-HPC/GPU-STREAM/pulls): please put your file in the OpenCL or CUDA results folders as appropriate in your local fork and submit a pull request for inclusion.

2. Email the file to tom.deakin@bristol.ac.uk

If the results look reasonable we will include them in the [Results list](https://github.com/UoB-HPC/GPU-STREAM/wiki/Results) and the results folder of the source code.