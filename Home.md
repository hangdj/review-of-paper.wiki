Welcome to the paper review wiki!
排序方式：
1. 按类别分类
2. 按年限分
3. 按会议等级
编辑内容
4. 几句话叙述方法，效果提升
5. 种子文献


# defect prediction
1. 20-ISSTA-Scaffle: bug localization on millions of files
1. 20-ISSTA-Can automated program repair refine fault localization? a unified debugging approach
1. 20-ICSE-Software Visualization and Deep Transfer Learning for Effective Software Defect Prediction
1. 20-I3E-A Suitable AST Node Granularity and Multi-Kernel Transfer Convolutional Neural Network for Cross-Project Defect Prediction
1. 19-ASE-Empirical Evaluation of the Impact of Class Overlap on Software Defect Prediction
1. 19-FSE-A comprehensive study on deep learning bug characteristics
1. 19-ISSTA-Codebase-adaptive detection of security-relevant methods
1. 19-ISSTA-Search-based test and improvement of machine-learning-based anomaly detection systems
1. 19-ICSE-Class Imbalance Evolution and Verification Latency in Just-in-Time Software Defect Prediction
1. 19-ICSE-LEOPARD: Identifying Vulnerable Code for Vulnerability Assessment Through Program Metrics
1. 19-SANER-Slice-Based Cognitive Complexity Metrics for Defect Prediction
* problem:lack metrics to estimate the effort of program understandability of system artifacts.These metrics help identify code that is more likely to have defects due to being challenging to comprehension
* solution:file level metrics :sliceCount sliceSize sliceIdentifier sliceCoverage+traditional metrics
* result:对比BMM,在10个数据集上AUC平均上升9%，NagR^2 +18%,F1+9%

1. Software Defect Prediction Using Bad Code Smells: A Systematic Literature Review

# bug localization
1. 20-AAAI-Control Flow Graph Embedding based on Multi-Instance Decomposition for Bug Localization
1. 19-ISSTA-DeepFL: integrating multiple fault diagnosis dimensions for deep fault localization
1. 19-SANER-Leveraging Contextual Information from Function Call Chains to Improve Fault Localization

* problem: In Spectrum Based Fault Localization, program elements such as statements or functions are ranked according to a suspiciousness score which can guide the programmer in finding the fault more efficiently. However, such a ranking does not include any additional information about the suspicious code elements.
* solution: Chain-Based FL 计算suspiciousness socore,使用weighted chain counts + 在调用链上使用Spectrum merge后location function
* result: 在6个数据集上 对比ochiai 49.3(0.89%) 61.1(1.00%) 11.9(0.11%)

1. 19-I3E-Deep Learning With Customized Abstract Syntax Tree for Bug Localization
1. 2018-ICMLA-Automated Vulnerability Detection in Source Code Using Deep Representation Learning

# log
20-IST-LTRWES: A new framework for security bug report detection
19-FSE-Robust log-based anomaly detection on unstable log data
19-USENIX-Security-Towards the Detection of Inconsistencies in Public Security Vulnerability Reports.pdf
19-ICSE-Mining Historical Test Logs to Predict Bugs and Localize Faults in the Test Logs

# code repair
1. 20-HOPPITY: LEARNING GRAPH TRANSFORMATIONS TO DETECT AND FIX BUGS IN PROGRAMS
1. 19-FSE-Exploring and exploiting the correlations between bug-inducing and bug-fixing commits
1. 19-FSE-Empirical review of Java program repair tools: a large-scale experiment on 2,141 bugs and 23,551 repair attempts
1. 19-ASE-Inferring Program Transformations From Singular Examples via Big Code

* problem: address the challenge  of inferring a program tranformation from one single example.
* soulution: code elements appearing in many files are general and should not be abstracted away.首先构造hypergraphs,用GunTree抽取AST的Modification,根据bigcode的统计指标infer transformations,最后matching and applying transformation
* result: 相比SYDIT 在C3数据集[570/3599/15.8%,103/3599/2.9%] 和SYDIT数据集[40/56/71.4%,39/56/69.6%]

1. 19-TSEM-An Empirical Study on Learning Bug-Fixing Patches in the Wild via Neural Machine Translation

* problem: perform an empirical study to assess the feasibility of using Neural Machine Translation techniques for learning bug-fixing patches for real defects
* solution: abstract code来减少vocab的大小，然后使用encoder(Bi-LSTM)-decoder(two-Bi-LSTM)网络
* result: BFP,CodRep 数据集 beam-size=1: 538/5835(9.22%) 65/3027(2.14%),beam-size=50 :2927/5835(50.16%) 807/3027(26.66%)

1. 2019-SANER-Sorting and Transforming Program Repair Ingredients via Deep Learning Code Similarities
1. 2018-ACMSIGSOFT-Shaping program repair space with existing patches and similar code
1. 2017-IJCAI-A-End-to-End Prediction of Buffer Overruns from Raw Source Code via Neural Memory Networks
1. 2017-ICSE-A-8-To Type or Not to Type: Quantifying Detectable Bugs in JavaScript
1. 2017-FSE-Automatic inference of code transforms for patch generation

# code generation
20-ACL-Program Synthesis from Natural Language  Using Recurrent Neural Networks
20-ACL-Incorporating External Knowledge through Pre-training for Natural Language to Code Generation
20-CoRR-Fast and Memory-Efficient Neural Code Completion
2017-ACL-Abstract Syntax Networks for Code Generation and Semantic Parsing

# code summary
2020-WWW-A-Leveraging Code Generation to Improve Code Retrieval and Summarization via Dual Learning
20-ACL-TAG : Type Auxiliary Guiding for Code Comment Generation
20-ACL-Learning to Update Natural Language Comments Based on Code Changes
20-ICLR-poster-Structured Neural Summarization
20-CoRR-Improved Code Summarization via a Graph Neural Network
19-ICSE-Learning to Spot and Refactor Inconsistent Method Names
2019-ICSE-A-9:A Neural Model for Generating Natural Language Summaries of Program Subroutines
19-NIPS-A-Code Generation as a Dual Task of Code Summarization
2019-ASE-A-8:Boosting Neural Commit Message Generation with Code Semantic Analysis

# code pattern
2019-ICSE-A-7:FOCUS: A Recommender System for Mining API Function Calls and Usage Patterns
2019-ICSE-A-7:Graph-Based Mining of In-the-Wild, Fine-Grained, Semantic Code Change Patterns
19-FSE-SAR: learning cross-language API mappings with little knowledge
17-CCS-A-Neural Network-based Graph Embedding for Cross-Platform Binary Code Similarity Detection
2016-ICSE-A-7:Mapping API elements for code migration with vector representations

# code retrieval
20-Journal-Enhancing example-based code search with functional semantics
2019-ASE-A-9:Multi-modal Attention Network Learning for Semantic Source Code Retrieval
19-ACL-A-coupling retrieval and meta-learning for context-dependent semantic parsing
19-ICSE-Active Inductive Logic Programming for Code Search
19-SP-Asm2Vec: Boosting Static Representation Robustness for Binary Clone Search against Code Obfuscation and Compiler Optimization




# codeclone
20-ISSTA-Functional code clone detection with syntax and semantics fusion learning
19-ICPC-Neural Detection of Semantic Code Clones via Tree-Based Convolution
* problem:using tree-based LSTM over Abstract Syntax Tree (CDLH). However, it does not fully leverage the structural information of code fragments, thereby limiting its clone-detection capability.
* solution:token-enhanced AST(AST+) ,Tree-based Convolution and Max pooling,continues binary tree,PACE
* result:CDLH,TBCCD在BitCloneBench :F1[0.82,0.97] ,和OJClone [0.57,0.99]

# code2vec

2019-ASE-A-8:Assessing the Generalizability of Code2vec Token Embeddings
2019-ICLR(poster)-A-:code2seq: Generating Sequences from Structured Representations of Code
2019-ICSE-A-8:A Novel Neural Source Code Representation Based on Abstract Syntax Tree
2019-ICSE-A-8:NL2Type: Inferring JavaScript Function Types from Natural Language Information
19-POPL-code2vec: learning distributed representations of code
19-FSE-SEntiMoji: an emoji-powered learning approach for sentiment analysis in software engineering
19-CoRR-Pre-trained Contextual Embedding of Source Code

# nlp
20-ACL-Code and Named Entity Recognition in StackOverflow
19-FSE-A learning-based approach for automatic construction of domain glossary from source code and documentation
19-FSE-Semantic relation based expansion of abbreviations
19-ACL-Learning Compressed Sentence Representations for On-Device Text Processing
16-ICML-A-Ask Me Anything: Dynamic Memory Networks for Natural Language Processing
2015-EMNLP-A-8:Effective Approaches to Attention-based Neural Machine Translation

# pre-train
2019-ACL-A-9:Transformer-XL: Attentive Language Models beyond a Fixed-Length Context
2019-ACL-A-9:BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding
2018-ACL-A-9:ELMo Deep contextualized word representations
2017-ACL-A-9:Tranformer :Attention Is All You Need
XLNet: Generalized Autoregressive Pretraining for Language Understanding
