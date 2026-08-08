# ColrowDB

## Overview

Ever loved columnar databases but also row-based ones at the same time? ColrowDB is a hybrid database that combines the best of both worlds!  
No more trading between the speed of columnar storage and the flexibility (and lightweight nature) of row-based storage.
ColrowDB allows you to store your data in a way that suits your needs, whether you want to optimize for analytical queries or transactional workloads.

## Runtime Model

ColrowDB only runs in docker. This is because it is designed to be lightweight, portable, and relys on a very slim alpine image.
It is also designed to be run in a containerized environment, making it easy to deploy and manage.