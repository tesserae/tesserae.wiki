We are often contacted by users who want to work with texts that are not in the public domain, and therefore cannot be uploaded to the Tesserae website. Right now the best solution to this problem is to download Tesserae and run it locally on your own machine. This article is designed to function as a simple introduction to running Tesserae locally. Along the way I will explain a few of the fundamental principles of the Tesserae algorithm and the organization of code and data in the Tesserae package. This should also help any DH adventurers interested in adapting or changing our open-source code.

Obtaining the Code
------------------
The first thing to do if you want to work with texts on your local machine is to get familiar with [the command line.](https://launchschool.com/books/command_line/read/introduction) Once you can navigate your way around the files on your computer, you're ready to [install Git.](https://linode.com/docs/development/version-control/how-to-install-git-and-clone-a-github-repository/) What Git does is coordinate new versions of the Tesserae code between multiple developers and users. So when I push some updates to the main Git repository, you can implement those changes on your copy with a single command, and if you don't like the changes you can 'rewind' to an earlier version of the code. There are a lot of complicated things you can do with Git, but most of them apply to developers who want to contribute to the code base (which you are more than welcome to do, as Tesserae is an open-source project). For our purposes today, you just need to clone the Tesserae repository onto your local machine.

<code>
git clone https://github.com/tesserae/tesserae.git
</code>

At this point it's important to note that, although the coders on our project have made their best effort to make Tesserae platform-independent, it is much easier to install and run on a Unix-based operating system such as Mac OS X or Linux. Windows machines use different command line syntax, and Windows has a tendency to encode text files differently. These problems are not insurmountable but they represent a set of challenges that I am not going to cover in this post.

Cloning the repository will create a folder on your machine with the Tesserae scripts and texts inside. Once it's done, navigate into the new folder.

<code>
cd tesserae
</code>


Setting Up Tesserae
-------------------
Let's talk about the organization of the repository. For the purposes of a home-user, there are four important folders inside the main Tesserae directory. When working from the command line, these folders and the main directory are where all the work takes place. The four important folders are organized around four discrete tasks:


* texts: organizing the corpus of texts that come with Tesserae 
* scripts: building an index of all the features in those texts to facilitate comparison
* data: storing the index of features in a 'chunked' and hierarchical way
* cgi-bin: comparing two or more texts according to various features and scoring the results

Tesserae consists of dozens of individual programs which are dedicated to small tasks. These short programs are called 'scripts' and they are written in a couple of different programming languages; most of the scripts are written in Perl, including the configuration script. These scripts need to be able to find each other, so the first thing we need to do is generate a 'configuration' file which will list the locations of Tesserae's various moving parts on your individual machine.

This process was originally implemented so that Tesserae files and folders could be re-organized without changing the way the system functions. That's important when Tesserae is installed on a webserver, because you might need to change the location of the html files that serve the web interface, but we won't need to move anything to operate Tesserae from the command line. So for our purposes this is just a necessary inconvenience. What we're going to do is run a script called configure.pl, which creates a file inside the /scripts folder called '.tesserae.conf' that tells Tesserae where all of its constituent parts are located. Without doing this first, none of the other scripts will operate because the first thing any Tesserae script does is lookup the current configuration file.

Assuming your command line interface is currently working in the 'tesserae' directory to which you navigated after cloning Tesserae, you can run the configuration script with the following input:

<code>
perl scripts/configure.pl 
</code>

Once the configuration table is generated, you will need to run install.pl to check the organizational structure of the /tesserae directory and create pointers in the appropriate places which will allow other Tesserae scripts to find the configuration table.

<code>
perl scripts/install.pl 
</code>

Once install.pl has run, you can perform a standard installation of the full Tesserae library of Latin and Greek by running the following command:

<code>
perl scripts/init.pl
</code>

The standard installation will take a long time, because it needs to process hundreds of texts, and it will cover three features: exact word matching, stem-based matching, and sound-based matching (which is based on character trigrams). Be advised that a this installation will also eat a lot of hard disk space–more than a dozen gigabytes. If you're happy with these features and you don't mind letting your computer take its time on the install, you can perform a Tesserae search as soon as it's done.

On the other hand if you want to do things more quickly or you don't want to create an index of all these features for every text, then there are a few more steps to take. First, to process multiple texts in parallel you'll need to [install a Perl module](http://www.cpan.org/modules/INSTALL.html) called Parallel::ForkManager. The command to do so looks like this: 

<code>
sudo cpan Parallel::ForkManager
</code>

The 'sudo' program allows the 'cpan' program to run as a super-user, which means it can make changes to your operating system. There are ways to install Parallel::ForkManager and other modules without using sudo, but they are beyond the scope of this article. Once Parallel::ForkManager is installed, you can add the '--parallel X' option to add_column.pl and add_col_stem.pl calls in order to process multiple texts simultaneously. This is memory-intensive and requires a multi-core processor, but it massively reduces compute time.

The next thing to do is to create an index for a text. This is a one-step process, and it can be done for multiple texts (or all of them) with a single command.

<code>
perl scripts/v3/add_column.pl texts/la/vergil.* --parallel 3
</code>

This command is structured the same way as the previous commands, with the addition of an 'argument' and an 'option.' In this example, the argument consists of the relative filepath "texts/la/vergil.*," which directs add_column.pl to the folder where the Vergil texts are located. The asterisk at the end of the argument is a wildcard character, and it tells add_column.pl to perform its function on everything in the texts/la/ folder which begins with the word 'vergil'. The option '--parallel 3' tells add_column.pl to process three texts simultaneously using Parallel::ForkManager. 

In order to make additional search features available, you must repeat the processing of this text with the script add_col_stem.pl and specify the relevant features, e.g.:

<code>
perl scripts/v3/add_col_stem.pl texts/la/vergil.* --parallel 3 --feature syn
</code>

Once all the relevant texts have been processed, you'll want to calculate the corpus statistics in order to use some of the advanced scoring and stopword features when you perform a search. This is done with the script 'corpus-stats.pl' which is located in the 'scripts/v3/' directory. The script must be run separately for each feature beyond 'word' and you must list the relevant languages. For example, to calculate the corpus statistics for synonyms in both Greek and Latin, use the following command:

<code>
perl scripts/v3/corpus-stats.pl la grc --feature syn
</code>

