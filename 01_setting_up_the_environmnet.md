01. Create a folder and rename it with your desired project name
       # jupyter_notebook_tutorial

02. open that folder

03. right click inside that folder and then click "Open in Terminal"

04. Create virtual environment. type "py -m venv venv"  #it means, Python, make a virtual environment named venv. 

05. activate that virtual environment
    # venv/scripts/activate

06. install your desired packages 
    # pip install pandas
    # pip install numpy
    # pip install matplotlib
            Installing pandas = buying a car
            numpy = the engine inside

            You don’t manually buy the engine — it comes with the car
            But knowing it exists helps when something breaks

07. check your installed packages
    # pip list

08. Create a jupyter notebook (optional)
    # pip install notebook
            You don’t need this if:
                    You’re using VS Code + Jupyter extension
                    and installed ipykernel
            You DO need this if: You want to run notebooks in a browser
    Launch the notebook
    # python -m notebook
            

09. Install ipykernel (connects this environment to Jupyter notebooks)
    # pip install ipykernel
            Think of it like:
                VS Code notebook = TV screen
                Your Python (venv) = computer
                ipykernel = HDMI cable

         Without the cable → nothing shows

10. Check ipykernel version
    # python -m ipykernel --version

11. check which python we are using and where is it located
    # python -c "import sys; print(sys.executable)"  

12. version of the python
    # python --version
    # py --version    

13. Troubleshoot if the cells not running
    make sure your inside the virtual environment(venv)
    # venv\Scripts\activate
    # python -m ipykernel install --user --name=venv --display-name "Python (venv)"

    then restart vs code completely

VS Code has two separate settings:

Interpreter (terminal / scripts) ✔ you set this correctly
Jupyter Kernel (notebook execution engine) ❌ still wrong

👉 Changing interpreter does NOT automatically change notebook kernel