![System Design Diagram](https://github.com/arpit2412/g8-serp2021/blob/main/resource/system%20design.png)

From the perspective of the entire project, we have designed 6 steps (figure 1) to realize the evaluation
of Cross-Domain Vulnerability Detection Methods. First is the information collection phase which is
the most crucial aspect of our project because this step will play a decisive role in determining the
direction and content of our project. During this phase, a certain number of deep learning methods in
relevant papers will be cited, and the public recognition of the methods will be regarded as two
important criteria for consideration. After determining the methods for further investigation, source
code from NVD[1], CVE[2] and other different published projects will be collected for training,
validation and prediction, because these websites and projects can provide our project with sufficient,
reliable, and professional labeled data to achieve our cross-domain evaluation goals. Meanwhile, the
following rules will be considered when selecting data:
● Only C/C++ source code
● If the data are open-source data set so other people can repeat our steps to replicate our work
● Will give priority to those data sets that have been cited multiple times in some related papers
After data collection is complete, the second step is to preprocess the data for enhanced reliability of
the results. Professional tools will be standardly utilized to extract the features of the labeled C/C++
source code data from NVD[1], CVE[2], and other different published projects. The purpose of data
preprocessing is to extract features from C/C++ source code for deep learning model training.
According to different model requirements, different data preprocessing methods would be utilized.
Regarding the correctness and effectiveness of the extracted features, our group chose to use some
professional 3rd party tools that are widely used to help us finish this job instead of writing our code.
The third step is to train the models from the papers within our scope. For those models that have
been supplied with the training data set in the paper, they will be retrained by our data set to verify
its authenticity. Meanwhile, for those models that have not been supplied with the training data, our
team must train these models according to the steps mentioned in these papers.
12
The fourth step is to define metrics for standardizing the performance of the different deep learning
approaches. To correctly evaluate cross-domain vulnerability detection methods, the choices for the
metrics should be acknowledged by a large number of researchers. During the first replication, the
TOP-K method was used by the paper to evaluate the performance of LSTM and Random Forest.
Furthermore, a unified evaluation method will be proposed after replicating all the models within our
scope, and this unified evaluation method would be used as a metric for evaluating the performance
of cross-domain vulnerability detection methods.
Steps 5 and 6 evaluate the findings and provide benchmark reports based on the above metric, and a
framework will be developed by some interfaces to ensure that the entire process of the project can
be easily reused. Additionally, the benchmark reports will be used to guide other developers to choose
which method performs the best and gives the most accurate results.