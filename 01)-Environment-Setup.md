## Clone the Repository
First install [git](https://git-scm.com) if you don't already have it.  Instructions for Mac, Windows or Linux can be found [here](https://www.atlassian.com/git/tutorials/install-git).  Then open a Mac Terminal or Windows PowerShell in your workspace folder (or wherever you keep your local repositories) and execute the following command.
```
git clone https://github.com/roachlong/column-level-encryption.git
cd column-level-encryption
git status
```


## Cockroach
If we're executing the PoC as a stand alone lab we can install and run a single node instance of cockroach on our laptops.  For Mac you can install CRDB with ```brew install cockroachdb/tap/cockroach```.  For Windows you can download and extract the latest binary from [here](https://www.cockroachlabs.com/docs/releases), then add the location of the cockroach.exe file (i.e. C:\Users\myname\AppData\Roaming\cockroach) to your Windows Path environment variable.

Then open a new Mac Terminal or PowerShell window and execute the following command to launch your single node database.
```
cockroach start-single-node --insecure --store=./data
```
Then open a browser to http://localhost:8080 to view the dashboard for your local cockroach instance


## Visual Studio Code
Not required, but recommended and very easy to use. On Mac you can install with brew install --cask visual-studio-code or you can download for your appropriate platform from [here](https://code.visualstudio.com/download). Then launch VS Code and open Extensions (Ctrl+Shift+X) or from the left hand toolbar to make sure you have the following extensions installed:
- YAML Language Support by Red Hat
- Search for and install Python (by Microsoft)

Then from the VS Code Explorer tab click Open Folder and navigate to your local column-level-encryption repository location and select the folder.


## Anaconda
Ensure you have Conda installed: ```conda --version```

If not, you can submit a request to download Anaconda from [here](https://www.anaconda.com/download).  You'll receive an email with the download link where you can select the installation package for your operating system.

Then open a terminal (inside VS Code or your system terminal) to create a virtual environment:
```
conda env create -f environment.yml
conda activate col-encrypt
```


## dbworkload
This is a tool we use to simulate data flowing into cockroach, developed by one of our colleagues with python.  We can install the tool with ```pip3 install "dbworkload[postgres]"```, and then add it to your path.  On Mac or Linux with Bash you can use:
```
echo -e '\nexport PATH=`python3 -m site --user-base`/bin:$PATH' >> ~/.bashrc 
source ~/.bashrc
```

For Windows you can add the location of the dbworkload.exe file (i.e. C:\Users\myname\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.9_abcdefghijk99\LocalCache\local-packages\Python39\Scripts) to your Windows Path environment variable.  The pip command above should provide the exact path to your local python executables.

Then execute ```dbworkload --help``` to confirm the installation setup.


## Sample Dataset
We're going to use Brandon Harris' [Sparkov Data Generation](https://github.com/namebrandon/Sparkov_Data_Generation) tool, which was added as a submodule of the example-ml-flow repository for demonstration purposes, and will need to be updated separately after you've cloned this repository.
```
git submodule update --init --recursive
```

We'll generate some sample data in the data/generated folder, creating variables in the terminal shell window to limit the scope of the data.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.

So on Mac
```
customers=10
days=10
start_date=$(date +"%m-%d-%Y")
end_date=$(date -v "+${days}d" +"%m-%d-%Y")
cd Sparkov_Data_Generation
../venv/bin/python ./datagen.py -n ${customers} -o ../data/generated ${start_date} ${end_date})
```

And on Windows
```
$customers=10
$days=10
$start_date=(Get-Date).ToString('MM-dd-yyyy')
$end_date=(Get-Date).AddDays($days).ToString('MM-dd-yyyy')
cd Sparkov_Data_Generation
../venv/Scripts/python ./datagen.py -n ${customers} -o ../data/generated ${start_date} ${end_date}
```