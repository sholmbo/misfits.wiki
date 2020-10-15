It is recommended to install misfits in a virtual environment. In the following
we will use the python3-venv package. To setup the virtual environment run
the following commands in your favorite terminal.

<pre><code>$ cd /my/virtual/environments
$ python3 -m venv --copies misfits
$ source misfits/bin/activate</code></pre>

After setting up and entering the environment we can clone misfits from
GitHub.

<pre><code>$ cd /my/software
$ git clone git@github.com:sholmbo/misfits.git</code></pre>

We can then install the requirements from the requirements file and finally
install misfits with the setup file.

<pre><code>$ cd /my/software/misfits
$ pip install -r requirements.txt
$ python3 setup.py install</code></pre>

To test if the install was successful, run the following command.

<pre><code>$ misfits --help</code></pre>