# Fingerprints

## Internal Architecture

```text
           +-------+
           | Image |
           +-------+
               |
               |          convolute
         +-----v------+               +-------+
         | Processing +<--------------+Kernels|
         +------------+               +-------+
               |
               |  Intermediate
               |  outputs
               |
         +-----v------+           +-------------------+
         | Extraction +<----------+ Feature Detection |
         +------------+           +-------------------+
               |
               |
               |
      +--------v---------+        +-------------+
      | Detection Result +------->+ Fingerprint |
      +------------------+        | Matching    |
                                  +-------------+
```

