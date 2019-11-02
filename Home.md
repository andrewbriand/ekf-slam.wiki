To run:

Start in the root directory of the repository
Make a build folder:

```
mkdir build
cd build
``` 
Now run cmake and make:
```
cmake ..
make
```

Then run (you can substitute the data you want to run)
```
./ekfslam ../data/world.dat ../data/sensor_data.dat 
```

This will generate a ton of .pngs in images. Do 
```
cd ../images
source make_mp4.sh
```
to turn them into an mp4 called output.mp4

