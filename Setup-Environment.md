- Setup python environment (using miniconda)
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