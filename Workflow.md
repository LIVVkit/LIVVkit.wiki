## Getting Set Up ##
The first steps to using LIVVkit are to gather the necessary resources.  You can get LIVVkit via the command: 
`git clone https://github.com/LIVVkit/LIVVkit.git`

If you are unsure if you have all of the necessary software to run LIVVkit read through the **Before Using** section [here](https://github.com/LIVVkit/LIVVkit/wiki).  LIVVkit can automatically handle external Python libraries for you.

## Running the Ice Sheet Model ##
If you are generating new data to process, read through the [benchmarking page](https://github.com/LIVVkit/LIVVkit/wiki/Benchmarking).  For the purpose of this tutorial we will assume that you have both your benchmark and model data already generated and residing in `/home/user/ism/bench` and `/home/user/ism/test`.

## Performing V&V ##
To run LIVVkit on the data generated per the previous section you can use the following commands:
```shell
> cd $LIVV
> ./livv.py \
  -t /home/user/ism/test \ 
  -b /home/user/ism/bench \
  -o /home/user/livv_results \
  --performance
```
This will generate the LIVVkit output in `/home/user/livv_results`, and run the performance testing if any data is available.  For a more detailed overview of the options you can use `./livv.py --help` or [read this page](https://github.com/LIVVkit/LIVVkit/wiki)
 
## Viewing the Output ##
To view the results from the previous section you can point your favorite web browser to `file://home/user/livv_results/index.html` or the url that corresponds to that path.
