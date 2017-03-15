The LibDEEP package contains a directory **LibDEEP/examples**, in which you can find some useful examples to work with our deep learning techniques.

---

##### RBM.c Usage

Usage: <code>RBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>

##### GaussianRBM.c Usage

Usage: <code>GaussianRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: variance value for gaussian<br>

##### DropoutRBM.c Usage

Usage: <code>DropoutRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>

##### DropoutGaussianRBM.c Usage

Usage: <code>DropoutGaussianRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: variance value for gaussian<br>

##### DropconnectRBM.c Usage

Usage: <code>DropconnectRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>

##### DRBM.c Usage

Usage: <code>DRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>

##### DropoutDRBM.c Usage

Usage: <code>DropoutDRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>

##### GaussianDRBM.c Usage

Usage: <code>GaussianDRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: variance value for gaussian<br>

##### DropoutGaussianDRBM.c Usage

Usage: <code>DropoutGaussianDRBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: variance value for gaussian<br>

---

##### DBM.c Usage

Usage: <code>DBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\> \<P11\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBM layers<br>
P11: output parameters file name<br>

##### TDBM.c Usage

Usage: <code>TDBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\> \<P11\> \<P12\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBM layers<br>
P11: temperature<br>
P12: output parameters file name<br>

##### DropoutDBM.c Usage

Usage: <code>DropoutDBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\> \<P11\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBM layers<br>
P11: output parameters file name<br>

##### DropconnectDBM.c Usage

Usage: <code>DropconnectDBM \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBM layers<br>
P11: output parameters file name<br>

---

##### DBN.c Usage

Usage: <code>DBN \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBN layers<br>

##### TDBN.c Usage

Usage: <code>TDBN \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\> \<P11\> \<P12\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBN layers<br>
P11: temperature<br>
P12: output parameters file name<br>


##### DropoutDBN.c Usage

Usage: <code>DropoutDBN \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBN layers<br>


##### DropconnectDBN.c Usage

Usage: <code>DropconnectDBN \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\> \<P7\> \<P8\> \<P9\> \<P10\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: output results file name<br>
P4: cross-validation iteration number<br>
P5: input parameters file name<br>
P6: number of epochs<br>
P7: batch size<br>
P8: number of iterations for Contrastive Divergence<br>
P9: training method (1 - CD | 2 - PCD | 3 - FPCD)<br>
P10: number of DBN layers<br>

---

##### EPNN.c Usage

Usage: <code>EPNN \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\></code>

P1: training dataset in the OPF file format<br>
P2: evaluating dataset in the OPF file format \(only required in learning phase\)<br>
P3: testing dataset in the OPF file format<br>
P4: output results file name<br>
P5: input parameters file name<br>
P6: best parameters output file name<br>

---

##### Linear_Regression.c Usage

Usage: <code>Linear_Regression \<P1\> \<P2\></code>

P1: training dataset in the OPF file format<br>
P2: learning rate<br>

---

##### Logistic_Regression.c Usage

Usage: <code>Logistic_Regression \<P1\> \<P2\> \<P3\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: learning rate<br>

---

##### PCA.c Usage

Usage: <code>PCA \<P1\> \<P2\> \<P3\></code>

P1: input file in the OPF file format<br>
P2: output file<br>
P3: percentage of the final number of dimensions<br>

---

##### ANN-RBF.c Usage

Usage: <code>ANN-RBF \<P1\> \<P2\> \<P3\> \<P4\></code>

P1: training dataset in the OPF file format<br>
P2: testing dataset in the OPF file format<br>
P3: 1 for OPF clustering or 2 for K-Means clustering<br>
P4: kmax value for OPF or number of clusters (k) for K-Means<br>