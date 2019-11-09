# Take in GPS and magnetometer data, rather than odometry
# Make the filter interact with EnvMap
## Figure out where the filter modifies its estimates of object's positions
It looks like they're stored in the state vector (EFKSlam::mu)

Their positions are set at ekfslam.cpp:96 if they have not been previously observed

They are modified at ekfslam.cpp:130 (as part of mu)

We could possibly make a subclass of Eigen::VectorXd that reads from and writes to the map.

Anywhere else they're modified?

Problem: do we resize mu and the other matrices when we encounter more obstacles? How do we go about doing this?

