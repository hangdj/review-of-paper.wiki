Welcome to the paper review wiki!
排序方式：
1. 按类别分类
2. 按年限分
3. 按会议等级
编辑内容
4. 几句话叙述方法，效果提升
5. 种子文献


# defect prediction
1. 20-ICSE-Understanding the Automated Parameter Optimization on Transfer Learning for CPDP: An Empirical Study
* problem:Most CPDP techniques involve two major steps, i.e., transfer learning and classification, each of which has at least one parameter to be tuned to achieve their optimal performance. This practice fits well with the purpose of automated parameter optimization. However, there is a lack of thorough understanding about what are the impacts of automated parameter optimization on various CPDP techniques.
* solution:组合transfer learning 和 classification algo 尝试四种调参方式，查看哪种效果好
* result:在有限资源下，优先transfer learning

1. 20-ICSE-Software Visualization and Deep Transfer Learning for Effective Software Defect Prediction
1. 2020-icse-A Large-Scale Empirical Study on Vulnerability Distribution within Projects and the Lessons Learned
* problem:Previous research either focuses on analyzing bugs rather than vulnerabilities, or only studies general vulnerability distribution among projects rather than the distribution within each project.
* solution:爬取code commit and Vul entry，分析vul属性（location,data,tyep,developer）,构建VCG，做共现性，依赖性分析
* result:Therefore, a higher complexity of code cannot necessarily induce more vulnerabilities, and complexity metrics in defect prediction cease to being effective for vulnerabilities....

1. 20-I3E-A Suitable AST Node Granularity and Multi-Kernel Transfer Convolutional Neural Network for Cross-Project Defect Prediction
* problem:the granularity of the AST nodes and the data distribution difference between projects may have negative impacts on the prediction performance, which many CPDP studies didn’t take into consideration
* solution:explores a better AST node granularity and proposes a CPDP framework based on multi-kernel transfer convolutional neural networks+ handcrafted features
* result:MK-TCNN DP-CNN DBN+ CNN DBN TCA+ TCA DG LR 0.494 0.482 0.476 0.467 0.445 0.446 0.481 0.481 0.472

1. 19-ASE-Empirical Evaluation of the Impact of Class Overlap on Software Defect Prediction
1. 19-FSE-A comprehensive study on deep learning bug characteristics
1. 19-ISSTA-Codebase-adaptive detection of security-relevant methods
1. 19-ISSTA-Search-based test and improvement of machine-learning-based anomaly detection systems
1. 19-ICSE-Class Imbalance Evolution and Verification Latency in Just-in-Time Software Defect Prediction
* problem:Most existing JIT-SDP work assumes that the characteristics of the problem remain the same over time.However, JIT-SDP may suffer from class imbalance evolution. Specifically, the imbalance status of the problem (i.e., how much underrepresented the defect-inducing changes are) may be intensified or reduced over time.This investigation is performed in a realistic scenario by taking into account verification latency – the often overlooked fact that labeled training examples arrive with a delay.
* solution:A Framework for Verification Latency Classification+Oversampling Rate Boosting (ORB)
* result:In particular, ORB’s |R0 − R1| was up to 45.38% better than OOB’s and up to 63.59% better than UOB’s.

1. 19-ICSE-LEOPARD: Identifying Vulnerable Code for Vulnerability Assessment Through Program Metrics
* problem:Metric-based :relies on machine learning and cannot work well due to the severe imbalance between non-vulnerable and vulnerable code or lack of features to characterize vulnerabilities. pattern-based methods : needs the prior knowledge of known vulnerabilities and can only identify similar but not new types of vulnerabilities
* solution:First, it uses complexity metrics to group the functions in a target application into a set of bins. Then, it uses vulnerability metrics to rank the functions in each bin and identifies the top ones as potentially vulnerable.
* result:在11个数据集上，对比LEOPARD ManualDown RF Gradient Boosting : 63.6 54.4 48.8 54.4(15%)

1. 19-NIPS-Devign: Effective Vulnerability Identification by Learning Comprehensive Program Semantics via Graph Neural Networks
* problem:it is a challenging and tedious process, and also requires specialized security expertise.Inspired by the work on manually-defined patterns of vulnerabilities from various code representation graphs and the recent advance on graph neural networks
* solution:AST+CFG+DFG+NCS
* result:在5个c/c++数据集上相比CNN,3-BiLSTM+att ,metrics+XGBoost都提升

1. 19-IJCAI-VulSniper: Focus Your Attention to Shoot Fine-Grained Vulnerabilities
* problem:some vulnerable and non-vulnerable code is hardly distinguishable, resulting in low detection accuracy.
* solution:AST+CFG 手工定义一系列特征
* result:在两个CWE数据集上，VulSniper DeepSIM，RATS，Flawfinder F1 80.6 64.4 51.0 46.3

1. 19-SANER-Slice-Based Cognitive Complexity Metrics for Defect Prediction
* problem:lack metrics to estimate the effort of program understandability of system artifacts.These metrics help identify code that is more likely to have defects due to being challenging to comprehension
* solution:file level metrics :sliceCount sliceSize sliceIdentifier sliceCoverage+traditional metrics
* result:对比BMM,在10个数据集上AUC平均上升9%，NagR^2 +18%,F1+9%

1. 19-CoRR-Transfer-Learning Oriented Class Imbalance Learning for Cross-Project Defect Prediction
* problem:--since the distribution differences between datasets from different projects, it is still a challenge to build high-quality CPDP models. --Unfortunately, class imbalanced nature of software defect datasets further increases the difficulty
* solution:propose a transferlearning oriented minority over-sampling technique (TOMO) based feature weighting transfer naive Bayes (FWTNB) approach (TOMOFWTNB) for CPDP by considering both classimbalance and feature importance problems.  --Differing from traditional over-sampling techniques, TOMO not only can balance the data but reduce the distribution difference.  --And then FWTNB is used to further increase the similarity of two distributions.
* result:on average, TOMO improves the G-Measure by 23.7%∼41.8%, and the MCC by 54.2%∼77.8%, respectively

1. 2018-ASE-node2defect: Using Network Embedding to Improve Software Defect Prediction
* problem:relied on user-defined network measures (e.g., degree statistics or centrality metrics), which are inflexible and require high computation cost, to describe the structural features.
* solution:walk +skip-gram+traditional metrics+classifiers
* result:15个java项目，全部提升一点

1. 18-ICSE-Is “Better Data” Better Than “Better Data Miners”?
* problem:Those studies did not (a) assess classifiers on multiple criteria and they did not (b) study how variations in the data affect the results
* solution:针对每个项目对SMOTE进行调参
* result:5*5 cross-validation study for 3,681 JAVA classes (containing over a million lines of code) from open source systems, SMOTUNED
* increased AUC and recall by 60% and 20% respectively

1. Software Defect Prediction Using Bad Code Smells: A Systematic Literature Review

# bug localization
1. 20-AAAI-Control Flow Graph Embedding based on Multi-Instance Decomposition for Bug Localization
1. 20-ISSTA:Can automated program repair refine fault localization? a unified debugging approach
* problem:can program repair in turn help with fault localization
* solution:suspicious computation + patch categorization + group aggregation + feedback-driven reranking
* result:在Defect4J MAR ：ProFL MCBFL Metallaxis MUSE SBFL 14.37 23.26 19.54 52.81 24.63 

1. 20-ISSTA:Scaffle: bug localization on millions of files
* problem:do not scale well to ultra-large scale, heterogeneous code bases that contain millions of code files written in multiple programming languages
* solution:先对line进行RNN编码，再对所有line进行RNN编码，再IR-based search
* result:在Android IOS PHP上 对比 Heuristics logic embeeding-based crash-path distance，Scaffle最高

1. 19-ISSTA-DeepFL: integrating multiple fault diagnosis dimensions for deep fault localization
1. 19-SANER-Leveraging Contextual Information from Function Call Chains to Improve Fault Localization
* problem: In Spectrum Based Fault Localization, program elements such as statements or functions are ranked according to a suspiciousness score which can guide the programmer in finding the fault more efficiently. However, such a ranking does not include any additional information about the suspicious code elements.
* solution: Chain-Based FL 计算suspiciousness socore,使用weighted chain counts + 在调用链上使用Spectrum merge后location function
* result: 在6个数据集上 对比ochiai 49.3(0.89%) 61.1(1.00%) 11.9(0.11%)

1. 19-I3E-LiangHL-Deep Learning With Customized Abstract Syntax Tree for Bug Localization
* problem:the ASTs of source code files used in existing methods have too many redundant or unrelated nodes, and hence result in longer training time, the curse of dimensionality, overfitting and a complex model
* solution:CAST enhances the tree-based convolutional neural network (TBCNN) model with customized ASTs, which distinguish between user-defined methods and system-provided ones to reflect their contributions leading to defects. Furthermore, customized ASTs group the syntactic entities with similar semantics and prune the ones with little or redundant semantics in order to facilitate the learning performance
* result:

1. 2018-ICMLA-Automated Vulnerability Detection in Source Code Using Deep Representation Learning
1. 18-ISSTA-Bench4BL: Reproducibility Study on the Performance of IR-Based Bug Localization
* problem:We report on a comprehensive reproduction study of six stateof-the-art IRBL techniques.
* solution:Locus(16),BLIA(15),AmaLgam(14)
* result:There is still room to improve the performance of IRBL

# log
1. 20-IST-LTRWES: A new framework for security bug report detection
1. 19-FSE-Robust log-based anomaly detection on unstable log data
1. 19-USENIX-Security-Towards the Detection of Inconsistencies in Public Security Vulnerability Reports.pdf
1. 19-ICSE-Mining Historical Test Logs to Predict Bugs and Localize Faults in the Test Logs
* problem:test runs can produce thousands of lines of logged output that make it difficult to find the cause of a fault in the logs. This problem is exacerbated by environmental failures that distract from product faults.
* solution:Log Abstraction+DiffWithPass+Frequency of test failures and faults+TF-IDF and line-IDF+Log Vectorization
* result:对比CAM LOGLINER find 89% of all faults

# code repair
1. 20-HOPPITY: LEARNING GRAPH TRANSFORMATIONS TO DETECT AND FIX BUGS IN PROGRAMS
1. 20-ISSTA CoCoNuT: Combining Context-Aware Neural Translation Models using Ensemble for Program Repair
* problem:rely on hard-coded rules, thus only fixing bugs following specific fix patterns. These rules require a significant amount of manual effort to discover and it is hard to adapt these rules to different programming languages
* solution:对buggy line 和context 使用单独的编码器+ensemble learning+decoder
* result：309个bug别人没有发现，缺点很慢

1. 19-FSE-Exploring and exploiting the correlations between bug-inducing and bug-fixing commits
1. 19-FSE-Empirical review of Java program repair tools: a large-scale experiment on 2,141 bugs and 23,551 repair attempts
* problem:hypothesis :the repairability of repair tools might not be generalized across different benchmarks
* solution:present a large-scale experiment using 11 Java test-suite-based repair tools and 2,141 bugs from 5 benchmarks. Our goal is to have a better understanding of the current state of automatic program repair tools on a large diversity of benchmarks.
* result:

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
1. 20-ACL-Program Synthesis from Natural Language  Using Recurrent Neural Networks
1. 20-ACL-Incorporating External Knowledge through Pre-training for Natural Language to Code Generation
1. 20-CoRR-Fast and Memory-Efficient Neural Code Completion
1. 2017-ACL-Abstract Syntax Networks for Code Generation and Semantic Parsing

# code summary
1. 2020-WWW-A-Leveraging Code Generation to Improve Code Retrieval and Summarization via Dual Learning
1. 20-ACL-TAG : Type Auxiliary Guiding for Code Comment Generation
* problem:Existing leading code comment generation approaches with the structure-to-sequence framework ignores the type information of the interpretation of the code, e.g., operator, string, etc.
* solution:TAG encoder + deocder(operation selection | word selection)+Hierarchical Reinforcement Learning
* result:WikiSQL[BLEU-4 35.2 35.8 31.0 17.6 22.0 25.7 6.7] ATIS(lambda-calculus) CoNaLa(python) ;TAG(R) TAG(B) T2S+CP Graph2Seq Tree2Swq P-G COde-NN ; 

1. 20-ACL-Learning to Update Natural Language Comments Based on Code Changes
* problem:formulate the task of automatically updating an existing comment when the corresponding body of code is modified.learns to correlate changes across two distinct language representations
* solution:to generate a sequence of edits that are applied to the existing comment to reflect the source code modifications.
* result:对比generation(12.4%)模型，edit 30.2% 

1. 20-ICLR-poster-Structured Neural Summarization
1. 20-CoRR-Improved Code Summarization via a Graph Neural Network
1. 19-ICSE-Learning to Spot and Refactor Inconsistent Method Names
1. 2019-ICSE-A-9:A Neural Model for Generating Natural Language Summaries of Program Subroutines
1. 19-NIPS-A-Code Generation as a Dual Task of Code Summarization
1. 2019-ASE-A-8:Boosting Neural Commit Message Generation with Code Semantic Analysis

# code pattern
1. 2019-ICSE-A-7:FOCUS: A Recommender System for Mining API Function Calls and Usage Patterns
1. 2019-ICSE-A-7:Graph-Based Mining of In-the-Wild, Fine-Grained, Semantic Code Change Patterns
1. 19-FSE-SAR: learning cross-language API mappings with little knowledge
1. 17-CCS-A-Neural Network-based Graph Embedding for Cross-Platform Binary Code Similarity Detection
1. 2016-ICSE-A-7:Mapping API elements for code migration with vector representations

# code retrieval
1. 20-Journal-Enhancing example-based code search with functional semantics
1. 2019-ASE-A-9:Multi-modal Attention Network Learning for Semantic Source Code Retrieval
1. 19-ACL-A-coupling retrieval and meta-learning for context-dependent semantic parsing
1. 19-ICSE-Active Inductive Logic Programming for Code Search
1. 19-SP-Asm2Vec: Boosting Static Representation Robustness for Binary Clone Search against Code Obfuscation and Compiler Optimization




# codeclone
1. 20-ISSTA-Functional code clone detection with syntax and semantics fusion learning
* problem:syntax-based :different syntax can implement the same functionality ;PDG semantics-based : a basic code block (a statement at least), too coarse ;granularity: a single method or a single file
* solution:use call graph identify the functionality AST+CFG 将图合并
* result:在OJClone 作者 ASTNN DeepSim CDLH DLC SourcererCC Deckard 的F1 0.96 0.95 0.76 0.57 0.00 0.14 0.10

1. 19-ICPC-Neural Detection of Semantic Code Clones via Tree-Based Convolution
* problem:using tree-based LSTM over Abstract Syntax Tree (CDLH). However, it does not fully leverage the structural information of code fragments, thereby limiting its clone-detection capability.
* solution:token-enhanced AST(AST+) ,Tree-based Convolution and Max pooling,continues binary tree,PACE
* result:CDLH,TBCCD在BitCloneBench :F1[0.82,0.97] ,和OJClone [0.57,0.99]

# code2vec
1. 20-PLDI-Blended, Precise Semantic Program Embeddings
* problem:--Existing approaches predominately learn to embed programs from their source code, and, as a result, they do not capture deep, precise program semantics.--models learned from runtime information critically depend on the quality of program executions, thus leading to trained models with highly variant quality
* solution:LiGer, learns program representations from a mixture of symbolic and concrete execution traces.encoder+decoder TreeLSTM Nested RNN
* result:在COSET语义分类任务 LIFER 比DYPRO 在F1 0.85 vs 0.81 ;在java方法名预测，LIGER DYPRO code2seq code2vec F1 32.30 29.60 25.07 13.87 

1. 2019-ASE-A-8:Assessing the Generalizability of Code2vec Token Embeddings
1. 2019-ICLR(poster)-A-:code2seq: Generating Sequences from Structured Representations of Code
1. 2019-ICSE-A-8:A Novel Neural Source Code Representation Based on Abstract Syntax Tree
1. 2019-ICSE-A-8:NL2Type: Inferring JavaScript Function Types from Natural Language Information
1. 19-POPL-code2vec: learning distributed representations of code
1. 19-FSE-SEntiMoji: an emoji-powered learning approach for sentiment analysis in software engineering
1. 19-CoRR-Pre-trained Contextual Embedding of Source Code
1. 19-arxiv Learning Scalable and Precise Representation of Program Semantics
* problem:by considering the source code only, the vast majority of neural networks do not capture a deep, precise representation of program semantics.
* solution:DYRPO 执行程序，记录内存状态进行RNN编码，对execution 序列进行RNN编码
* result:对10个解决某一问题的算法函数做语义分类，对比TreeLSTM0.61 GGNN0.66 DYPRO 0.78

# nlp
1. 20-ACL-Code and Named Entity Recognition in StackOverflow
problem:a lack of fundamental NLP techniques for identifying code tokens or software-related named entities that appear within natural language sentences.
solution:The input features include unigram word and 6-gram character probabilities from two language models (LMs),We first transform each ngram probability into a k-dimensional vector using Gaussian binning,then feed the vectorized features into a linear layer, concatenate the output with FastText character-level embeddings, and pass them through another hidden layer with sigmoid activation.We predict the token as a codeentity if the output probability is greater than 0.5. This binary prediction is then converted into a vector and used as an input to the SoftNER model.
result:SoftNER Fine-tuned BERTOverflow Fine-tuned BERT Atten-BiLSTM-CRF BiLSTM-CRF Feature-based CRF 79.10 68.12 57.54 78.41 68.68 51.12

1. 19-FSE-A learning-based approach for automatic construction of domain glossary from source code and documentation
1. 19-FSE-Semantic relation based expansion of abbreviations
1. 19-ACL-Learning Compressed Sentence Representations for On-Device Text Processing
1. 16-ICML-A-Ask Me Anything: Dynamic Memory Networks for Natural Language Processing
1. 2015-EMNLP-A-8:Effective Approaches to Attention-based Neural Machine Translation

# pre-train
1. 2019-ACL-A-9:Transformer-XL: Attentive Language Models beyond a Fixed-Length Context
1. 2019-ACL-A-9:BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding
1. 2018-ACL-A-9:ELMo Deep contextualized word representations
1. 2017-ACL-A-9:Tranformer :Attention Is All You Need
1. XLNet: Generalized Autoregressive Pretraining for Language Understanding
