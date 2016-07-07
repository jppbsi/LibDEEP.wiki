LibDEEP can be easily installed in Unix-based systems by just following these steps:
 * Install GNU Scientific Library (GSL) at http://www.gnu.org/software/gsl.

 * Install LibOPF Library at https://github.com/jppbsi/LibOPF. Type <code>cd LibOPF</code>, and then type <code>make</code> to build it. 

 * Now, simply <code>git clone</code> this project. The system will create a directory named **LibDEEP**. Type <code>cd LibDEEP</code>, and then type <code>make</code> to build it.

 * For each technique that will be used, type <code>cd LibDEEP/examples</code>, choose your technique folder and inside it type another <code>make technique_name</code> in order to compile it. For example, if you wish to use RBM, enter **examples/RBM** and type <code>make RBM</code>.

However, you may find installation issues under OS X. If you have any problem, please let us know. It is advised to use GNU/gcc compiler, instead the one available from Xcode. [Here there is a nice tutorial to install GNU/gcc on OS X systems.](http://www.ficksworkshop.com/blog/14-coding/65-installing-gcc-on-mac)