- Setup python environment (using miniconda)
    - Preferably install tensorflow using conda if available (due to efficient libraries), see: http://www.kurious.pub/blog/Stop-Installing-Tensorflow-using-pip-for-performance-sake-3
    
```
chmod +x Miniconda3-latest-Linux-x86_64.sh 
./Miniconda3-latest-Linux-x86_64.sh 
conda config --set auto_activate_base false
conda create -n deeplearning python=3.6
conda activate deeplearning
pip install tensorflow==2.0.0-beta1 
pip list
pip install --upgrade gensim
pip install nltk
```