# Fingerprints

## Internal Architecture

```text
           +-------+
           | Image |
           +-------+
               |
         +-----v------+    convolute  +---------+
         | Processing +<--------------+ Kernels |
         +------------+               +---------+
               |
               | intermediate outputs
               |
         +-----v------+           +-------------------+
         | Extraction +<----------+ Feature Detection |
         +------------+           +-------------------+
               |
               |
      +--------v---------+        +----------------------+
      | Detection Result +------->+ Fingerprint Matching |
      +------------------+        +----------------------+
                                 
```

