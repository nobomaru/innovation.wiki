Jupyter + Pandasのセットアップ（[参考](https://qiita.com/junichiro/items/fe312b0fae65e7baad90)）

````brew install anyenv
anyenv init
mkdir -p ~/.anyenv/plugins
git clone https://github.com/znz/anyenv-update.git ~/.anyenv/plugins/anyenv-update
anyenv update
anyenv install pyenv
pyenv install miniconda3-4.7.12
pyenv global miniconda3-4.7.12
conda install numpy
conda install pandas
conda install jupyter
````

Jupyter Notebookの実行
````
% jupyter notebook
````
