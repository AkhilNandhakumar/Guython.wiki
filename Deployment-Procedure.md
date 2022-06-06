Steps to update deployment site @ https://nighthawktutoring.tk/
1. connect to instance and run following commands in succession:

`cd ~/Guython`

`source Guython/bin/activate`

`git pull`

`pip install -r requirements.txt`

`sudo systemctl restart Guython.service`

`sudo systemctl status Guython.service`

if there are no errors, then website is ready to go
2. keyboard interrupt: press ctrl+c (works on mac as well)
3. go to deployment @ https://nighthawktutoring.tk/ to check whether it updated
4. if not:
5. go to aws & login
6. go to N. California Region
7. click instances on the left bar
8. click on the string of numbers next to the "Guython" instance
9. click instance state and click reboot instance
10. repeat steps 1-3 again, if doesn't work, then contact Punarvasu Sangam on slack