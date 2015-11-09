This section covers setting up the server on a debian based machine like Ubuntu

## Server

* Install Python Dev

<pre>
$ sudo apt-get install python-dev
</pre>


* Install virtualenv

<pre>
$ sudo pip install virtualenv
</pre>

Note: If pip is not installed in the machine, install pip using the command <pre>$ sudo apt-get install python-pip</pre> . This will install a old version of pip. Please update it to the latest pip version with command 

<pre>
$ pip install --upgrade pip
</pre>

* Create a virtual environment

<pre>
$ virtualenv venv
</pre>

* Activate the virtual environment

<pre>
$ cd venv/
$ source bin/activate
(venv)$ 
</pre>

#### Check out the code

> Make sure you check out the code while you are in the virtual base directory.

<pre>
(venv) $ git clone https://github.com/sriramrathinavelu/attendanceSWE2015.git
</pre>

If you get an error "git command not found" please install git using the command <pre>sudo apt-get install git</pre>

If you get a permission denied error, you will have to generate public keys and update the github ssh keys or clone your own repository. you can find help on this topic online

#### Mongo DB

* Installation

Use instructions from official mongodb website to install it (Server being a debian machine, I used the instructions from the link https://docs.mongodb.org/manual/tutorial/install-mongodb-on-debian/)

* Setting Up Db (Schema)

<pre>
$ mongo
</pre>

Use the command mongo to activate the mongo db client shell

<pre>
> use SAT
</pre>

use this command to create a new database (schema) called SAT

* Setting up a User

<pre>
> db.createUser({user:"SATadmin", pwd:"SATadmin", roles:[{role:"readWrite", db:"SAT"}]})
Successfully added user: {
        "user" : "SATadmin",
        "roles" : [
                {
                        "role" : "readWrite",
                        "db" : "SAT"
                }
        ]
}
</pre>

Use this command to create a new user called SATadmin in mongodb. django will connect with mongo db using this user