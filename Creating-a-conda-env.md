If you want to run the demos on your laptop/Mac (I use a Mac) you need to create a software environment.

I normally use Anaconda. 

These are the steps that you can follow to create the environment:
```
conda create -n oci_speech python=3.9
conda activate oci_speech
pip install oci -U
pip install ocifs -U
pip install soundfile
pip install streamlit -U
pip install tqdm
```

At this point you need only to config oci library, creating the key-pair.

Additional libraries:

If you want to use demo3, to compute WER, you need to run tese additional commands:
```
pip install evaluate
pip install jiwer
```