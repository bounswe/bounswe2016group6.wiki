## Dev/Test Tools Setup

### Amazon Web Services and Tomcat Setup
Our amazon server is up and running. You can visit the tomcat interface from 
[here](http://ec2-54-186-213-92.us-west-2.compute.amazonaws.com:8080).
Credentials to login to server is shared with all group members. You can visit the
server app with those credentials.

Our test project is deployed in our amazon server. You can visit the webpage from
[here](http://ec2-54-186-213-92.us-west-2.compute.amazonaws.com:8080/TestProject/).

Additionally, you can connect to the server via SSH. Instructions for doing so is
explained in [Local Setup for Connecting to the Linux Machine](https://github.com/bounswe/bounswe2016group6/wiki/Dev-Test-Tools-Setup#local-setup-for-connecting-to-the-linux-machine). Note that
only the group members may connect to the server via SSH with the shared private
key file.

### Local Setup for Connecting to the Linux Machine
#### Linux, Mac
* Make sure SSH is installed on your machine.
* Download the cmpe352group6.pem file from our drive.
* Go to the directory where cmpe352group6.pem file is.
* `chmod 400 cmpe352group6.pem` from the terminal.
* `ssh -i "cmpe352group6.pem" ec2-user@ec2-54-186-213-92.us-west-2.compute.amazonaws.com` from the terminal.

#### Windows
* Download the [server instruction file](https://d1b10bmlvqabco.cloudfront.net/attach/i5pbxkrwyq0741/i5pc4pzisje6cg/ifiad7anzz3t/Setting_Up_CMPE_451_Deployment_Server_on_Amazon.docx).
* Go over the
  * Download and Install Putty
  * Connect via SSH using Putty
  * Transferring Files to Your Linux Instance Using WinSCP  
  parts in the file.

### Local Development Setup
#### Required Tool Versions
##### jdk 1.8.0\_92
* Remove any previous Java installation on your platform.
* Download Java SE Development Kit 8u92 for your platform from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
* For Windows and Mac,
  * execute the installer.
* For Linux,
  * extract the downloaded tar archive to any location you want.
  * add the following lines to your .bashrc
  ```bash
  JAVA_HOME=<location of the extracted folder>
  export JAVA_HOME
  PATH=$JAVA_HOME/bin:$PATH
  export PATH
  ```

##### apache tomcat 8.0.33
* Download binary distribution of apache tomcat for your platform from [here](http://tomcat.apache.org/download-80.cgi).
* Extract the compressed file to any folder on your machine.

##### doxygen
* Download the binary distribution for your platform from [here](http://www.stack.nl/~dimitri/doxygen/download.html).

##### git
* For Linux and Mac, install git from terminal using the installed package
manager (apt-get, yum, rpm, ...).
* For Windows, download git from [here](https://git-scm.com/downloads), and
install it.

##### eclipse mars
* Download Eclipse Java EE Mars for your platform from [here](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2).
* Extract it to any location you want.
* Open eclipse.
* From eclipse, Window > Preferences > Server > Runtime Environment > Add > Apache Tomcat 8.0 > location of your apache-tomcat-8.0.33 folder > OK.

##### download project repository
* From eclipse, search for **clone** in eclipse quick access on top right.
* Select **clone a git repository**.
* URL is https://github.com/bounswe/bounswe2016group6.git
* Enter github username and password.
* Click Next.
* Choose where you want to store the repository.
* Click Finish.
* Go to Git perspective by searching for it in quick access and finding git
perspective.
* Open bounswe2016group6. Open Working Tree.
* Right click TestProject > Import Projects > Import existing eclipse projects.
* Next > Finish.
* Go back to Java EE perspective.

##### eclox plugin eclipse
* From eclipse, Help > Install New Software > Paste http://download.gna.org/eclox/update
to **Work with** search bar > Add > Select eclox and install it.
* Check if eclox finds doxygen from Window > Preferences > search for doxygen.
If you see an item, then eclox sees doxygen. If you don't see any, then click add
and point the parent directory of doxygen executable you've previously installed.
* Find the @ sign in the icon bar and click it.
* Point the doxyfile under TestProject.
* Now eclox is all set. You can generate doxygen comments by clicking on @ sign
any time.

##### run the project
* Make sure you are in Java EE perspective.
* Right click TestProject > Run as > run on server.
* Server host name should be localhost, server name should be apache tomcat 8.0
* Click Finish.
* If you see the main page of our test project where everyone's name can be seen,
then you have successfully completed the setup!

##### eclipse git workflow
* After you make your changes, you can push to our remote repository by switching to Git perspective from eclipse, right-clicking bounswe2016group6 and choosing **commit**. After selecting which files to commit and editing your commit message, you can either commit or commit and push.
* When you want to pull the changes done by others, switch to Git perspective, right-click bounswe2016group6 and choose **pull**.
* For a more comprehensive tutorial on how to use git from eclipse, please refer to [Egit tutorial](http://eclipsesource.com/blogs/tutorials/egit-tutorial/).
