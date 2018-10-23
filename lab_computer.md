# How to setup the lab computer:

TODO


# How to setup the lab computer to talk to the new vehicle:

1. Run the following commands on the _lab computer_ to ensure that it can talk to ROS master with the appropriate `name_of_object`:
```bash
cd ~/envs
cp template.sh name_of_object.sh
sed -i 's/template/name_of_object/g' name_of_object.sh
```
