# COSMOS Ingestion Pipeline Setup and Usage
### **Last updated: 09/16/2021**
This page documents how to setup and run the COSMOS ingestion pipeline on the various ML4AI servers. Currently the only supported server is `kraken` and the pipeline is failing with a known issue on `carp` (documented below).

## Initial server setup
The following is a list of required software (paired with setup guides) that will install all pre-requisite software on a new ML4AI lab server needed to run the COSMOS Ingestion Pipeline. This is only required when a new (GPU-enabled) server is being setup.

**NOTE:** these instructions are intended for a server running the Ubuntu 20.04 operating system.

1. Install Nvidia graphics drivers
2. Install Nvidia CUDA drivers
3. Install Nvidia CuDNN drivers
4. Verify the Nvidia CUDA/CuDNN by downloading and running the MNIST sample located here:
5. Install the docker-ci runtime environment
6. Install Nvidia-docker (sometimes called nvidia-docker2 or nvidia-container-toolkit)
7. Install docker-compose (ensure this is an up-to-date version -- 1.29.2 works well)
8. Restart the Docker daemon
9. Verify that the installed GPUs are reachable in docker using the following command:

## Ingestion pipeline setup
- Ensure your user account is in the `ai` and `docker` user groups
- Clone the [Cosmos repository](https://github.com/UW-COSMOS/Cosmos) to a location in your home directory (for this document we will use `/home/my_username/Cosmos` to refer to that location)
- Create a data directory structure.
  - The root of my data directory structure will be `/home/my_username/COSMOS-data/`.
  - Add the following sub-directories:
    - `/home/my_username/COSMOS-data/input_files/`
    - `/home/my_username/COSMOS-data/output_files/`
    - `/home/my_username/COSMOS-data/tmp_files/`
  - Change the file permissions on the root dir and all child dirs to allow full access with the command:
    - `chmod -R 777 /home/my_username/COSMOS-data/`
    - This is necessary for COSMOS to read/write data in these dirs (execution access is also needed for some reason)

## Transferring data to/from ML4AI Lab servers


## Running the ingestion pipeline


## Best practices


## Known issues
