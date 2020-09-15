根据bug report 自动从源码文件中发现错误文件， 根据相关度排序，减小搜索空间
作者前一份工作(Gharibi, Rasekh, & Sadreddini, 2017)
Rahman et al. (2015)
BRTracer proposed by Wong et al. (2014), 
AmaLgam proposed by Wang and Lo (2014), 
BLUiR proposed by Saha et al. (2013), 
BugLocator proposed by Zhou et al. (2012), 





# spectrum-based:需要不同执行程序之间的频谱信息，以帮助定位故障。需要test suite 执行程序收集执行信息。缺点缺少test cases使得很难收集正确和错误的执行轨迹。优点基于频谱的方法可以更准确地找到错误语句或基本块;然后，他们将这些程序元素按照其错误的可疑程度进行排序

* Le, Lo, Le Goues, & Grunske,2016;Savant 在一个学习排名策略中使用可能不变的差别和可疑分数作为特征，根据它们是失败原因的可能性来排名方法 。有四个步骤:方法聚类和测试用例选择、不变量挖掘、特征提取和方法排序
Le, T.-D. B., Lo, D., Le Goues, C., & Grunske, L. (2016). A learning-to-rank based fault localization approach using likely invariants. Proceedings of the 25th international symposium on software testing and analysis (pp. 177–188). New York, NY: ACM. https://doi.org/10.1145/2931037.2931049.

* Le, Oentaryo, and Lo (2015) adaptive multi-modal bug localization (AML)
Le, T.-D. B., Oentaryo, R. J., & Lo, D. (2015). Information retrieval and spectrum based bug localization: Better together. Proceedings of the 10th joint meeting on foundations of software engineering (pp. 579–590). New York, NY: ACM. https://doi.org/10.1145/2786805.2786880

* Abreu, Zoeteweij, Golsteijn, & van Gemund, 2009; 
Abreu, R., Zoeteweij, P., Golsteijn, R., & van Gemund, A. J. C. (2009). A practical evaluation of spectrum-based fault localization. Journal of Systems and Software,82(11), 1780–1792. https://doi.org/10.1016/j.jss.2009.06.035.

* SOBER Liu, Fei, Yan, Han, & Midkiff, 2006 对正确和不正确的程序执行中的谓词评估进行建模，如果一个谓词在不正确执行中的评估模式与正确的评估模式有显著差异，则将其视为错误相关谓词
Liu, C., Fei, L., Yan, X., Han, J., & Midkiff, S. P. (2006). Statistical debugging: A hypothesis testing-based approach. IEEE Transactions on Software Engineering, 32(10),831–848. https://doi.org/10.1109/TSE.2006.105.

* Jones & Harrold, 2005; 它的基本思想是，如果一个程序元素在失败的执行中比在正确的执行中出现得更频繁，那么它就被认为是更可疑的
Jones, J. A., & Harrold, M. J. (2005). Empirical evaluation of the tarantula automatic fault-localization technique. Proceedings of the 20th IEEE/ACM international conference on automated software engineering (pp. 273–282). New York, NY: ACM. https://doi.org/10.1145/1101908.1101949

# IR-based：静态的，不需要程序运行时信息
* 20-AAAI-Control Flow Graph Embedding based on Multi-Instance Decomposition for Bug Localization

* 20-AAAI-Transfer Learning for Anomaly Detection through Localized and Unsupervised Instance Selection

* 20-IJCAI-COOBA: Cross-project Bug Localization via Adversarial Transfer Learning

* 20-ISSTA:Can automated program repair refine fault localization? a unified debugging approach
problem:can program repair in turn help with fault localization
solution:suspicious computation + patch categorization + group aggregation + feedback-driven reranking
result:在Defect4J MAR ：ProFL MCBFL Metallaxis MUSE SBFL 14.37 23.26 19.54 52.81 24.63

* 20-ISSTA:Scaffle: bug localization on millions of files
problem:do not scale well to ultra-large scale, heterogeneous code bases that contain millions of code files written in multiple programming languages
solution:先对line进行RNN编码，再对所有line进行RNN编码，再IR-based search
result:在Android IOS PHP上 对比 Heuristics logic embeeding-based crash-path distance，Scaffle最高

* 19-ISSTA-DeepFL: integrating multiple fault diagnosis dimensions for deep fault localization

* 19-IJCAI-Dynamic slicing and spectrum-based FL

* 19-NIPS-neural-attribution-for-semantic-bug-localization-in-student-programs

* 19-SANER-Leveraging Contextual Information from Function Call Chains to Improve Fault Localization
problem: In Spectrum Based Fault Localization, program elements such as statements or functions are ranked according to a suspiciousness score which can guide the programmer in finding the fault more efficiently. However, such a ranking does not include any additional information about the suspicious code elements.
solution: Chain-Based FL 计算suspiciousness socore,使用weighted chain counts + 在调用链上使用Spectrum merge后location function
result: 在6个数据集上 对比ochiai 49.3(0.89%) 61.1(1.00%) 11.9(0.11%)

* 19-I3E-LiangHL-Deep Learning With Customized Abstract Syntax Tree for Bug Localization
problem:the ASTs of source code files used in existing methods have too many redundant or unrelated nodes, and hence result in longer training time, the curse of dimensionality, overfitting and a complex model
solution:CAST enhances the tree-based convolutional neural network (TBCNN) model with customized ASTs, which distinguish between user-defined methods and system-provided ones to reflect their contributions leading to defects. Furthermore, customized ASTs group the syntactic entities with similar semantics and prune the ones with little or redundant semantics in order to facilitate the learning performance
result:

* 2018-ICMLA-Automated Vulnerability Detection in Source Code Using Deep Representation Learning

* 18-ISSTA-Bench4BL: Reproducibility Study on the Performance of IR-Based Bug Localization
problem:We report on a comprehensive reproduction study of six stateof-the-art IRBL techniques.
solution:Locus(16),BLIA(15),AmaLgam(14)
result:There is still room to improve the performance of IRBL

* 18-Leveraging textual properties of bug reports to localize relevant source files 在本文中，我们提出了一种多组件的错误定位方法，它利用了错误报告和源文件的不同文本属性，以及以前修复的错误报告和新收到的错误报告之间的关系。该方法采用信息检索、文本匹配、堆栈跟踪分析和多标签分类等方法来提高缺陷定位的性能。
* Hoang, Thong Van-Duc, Richard J. Oentaryo, Tien-Duy Bui Le, and David Lo. "Network-Clustered Multi-Modal Bug Localization." IEEE Transactions on Software Engineering, 2018. 
* Xiao, Yan, Jacky Keung, Kwabena E. Bennin, and Qing Mi. "Machine translation-based bug localization technique for bridging lexical gap." Information and Software Technology 99, 2018, pp.58-61. 

* Zhou, Tong, Chen, & Han, 2017; 提出了一种利用错误报告的POS特性和源文件之间的调用关系的方法。他们的方法有两个模块，为两种不同的用户需求推荐源文件。第一个模块试图最大限度地提高第一个推荐文件的准确性，而另一个模块旨在提高整个缺陷文件列表的准确性。该方法在一些开源项目中进行了评估，它们为其模块报告了单独的结果。他们还将结果与没有使用类似错误报告的bug locator版本进行了比较。

* Youm, Klaus Changsun, June Ahn, and Eunseok Lee. "Improved bug localization based on code change histories and bug reports." Information and Software Technology 82, 2017, pp.177-192.
* Lam, An Ngoc, Anh Tuan Nguyen, Hoan Anh Nguyen, and Tien N. Nguyen. "Bug localization with combination of deep learning and information retrieval." In Program Comprehension (ICPC), 2017 IEEE/ACM 25th International Conference on, IEEE, 2017, pp. 218-229. 

* Wang & Lo, 2016  同一作者在另一项研究中(Wang & Lo, 2016)又在他们的系统中增加了两种信息来源，以进一步改进该方法。这个新方法被称为AmaLgam+，它将堆栈跟踪和报告器信息这两个新组件合并到以前的组件中。这些分量的得分与每个分量的贡献权重线性组合。然后使用遗传算法估计权重。结果优于或匹配以前的方法，特别是对于有更多历史数据的项目

* Wen, Wu, and Cheung (2016)讨论了文件的粗粒度和提出Locus，它是一种在文件级别和在源文件更改的更细粒度上定位错误的方法。他们的想法是，源文件中导致错误的更改是开发人员发现和修复错误的重要线索。为了实现他们的目标，他们使用了源文件中已更改的行、未更改的行、提交日志、提交时间戳和更改历史记录。轨迹在源文件级别和变更级别上都被评估。

*  Uneno, Mizuno, and Choi (2016)提出了DrewBL来克服词法不匹配问题。DrewBL给出了从bug报告和源文件到Word2Vec的各种术语(Mikolov, Sutskever, Chen, Corrado， & Dean, 2013)，并构建了语义向量空间模型(sVSM)来计算它们之间的相关性。DrewBL本身并不具有很高的准确性，因此它们将其得分与基于组件名称标记的组件得分以及BugLocator和bug spot两种现有方法的得分结合起来，BugLocator和bug spot使用了bug修复历史记录。这种组合方法被称为CombBL，它比DrewDL具有更好的精度。在我们的工作中，我们使用预训练Glove(Pennington, Socher， & Manning, 2014)词向量来解决词汇失配问题。预先训练好的词向量是在一个更大的数据集上训练的，当软件项目的历史数据不够大，并且源文件术语之间的邻近关系不像通常的自然语言文本那样训练好的词向量时，它是一个健壮的选择。


* Wen, Ming, Rongxin Wu, and Shing-Chi Cheung. "Locus: Locating bugs from software changes." In Automated Software Engineering (ASE), 2016 31st IEEE/ACM International Conference on, IEEE,2016, pp. 262-273. 
* Wang, Shaowei, and David Lo. "AmaLgam+: Composing rich information sources for accurate bug localization." Journal of Software: Evolution and Process 28, 2016, pp. 921-942. 
* Huo, Xuan, Ming Li, and Zhi-Hua Zhou. "Learning Unified Features from Natural and Programming Languages for Locating Buggy Source Code." In IJCAI, 2016, pp. 1606-1612. 

* Rahman, Ganguly, & Sakib, 2015;扩展了BugLocator，并添加了与之匹配的经常固定的文件和类名。“经常固定文件”的得分是根据前一个错误报告中出现固定文件的次数计算的，而类名匹配得分是根据错误报告中出现的类名计算的。最终的排名分数是根据这些分数的组合计算出来的。使用BugLocator dataset中的两个项目和它们自己的一个新项目来评估这种方法

* Lam, Nguyen, Nguyen, andNguyen (2015) 使用深度神经网络(DNN)了解bug报告、源文件和文档术语之间的相关性。他们将使用rVSM计算出的相关性特征和文本相似性特征(Zhou et al.， 2012)和一个项目的bug修复历史记录输入另一个DNN，将它们组合起来，给出最终的排名得分。他们的新模型被称为HyLoc，并在几个现实世界的项目中进行评估。结果表明，与以往的一些方法相比，该方法具有更高的精度。
 
* Le, Tien-Duy B., Richard J. Oentaryo, and David Lo. "Information retrieval and spectrum based bug localization: better together." In Proceedings of the 2015 10th Joint Meeting on Foundations of Software Engineering, ACM, 2015, pp. 579-590. 
* Lam, An Ngoc, Anh Tuan Nguyen, Hoan Anh Nguyen, and Tien N. Nguyen. "Combining deep learning with information retrieval to localize buggy files for bug reports (n)." In Automated Software Engineering (ASE), 2015 30th IEEE/ACM International Conference on,. IEEE, 2015, pp. 476-481. 

* Le, T.-D. B., Thung, F., & Lo, D. (2014). Predicting effectiveness of IR-based bug localization techniques. 25th IEEE international symposium on software reliability engineering (pp. 335–345). Piscataway, NJ: IEEE. https://doi.org/10.1109/ISSRE.2014.39.



* Wong et al., 2014; 利用分割和堆栈跟踪分析，提高了缺陷定位的性能。给定一个缺陷报告，他们将源文件划分为一系列大小相同的段，并使用与缺陷报告最相似的段来表示每个源文件。他们还分析了错误报告并提取了堆栈跟踪，以便在堆栈跟踪中支持错误的源文件。他们的工具的实现称为BRTracer，并且他们将其构建在BugLocator之上。使用与BugLocator相同的数据集进行评估，它们取得了比BugLocator更好的性能。我们从这项研究中得到了使用堆栈跟踪的直觉，但是我们利用它们的方式在源文件提取和基于堆栈跟踪中出现的文件的源文件评分方面都是不同的。我们的源文件提取更加精确，因为它不仅使用包含确切源文件名的堆栈帧，而且还尝试以未知的源形式提取堆栈帧的源文件名。此外，还检查源文件的包名(如果存在)，以避免从不同包中的相同文件名得到误报。对于评分的情况，BRTracer为级别超过10的源文件和那些直接在堆栈跟踪源文件中使用的源文件给出恒定的评分

* Ye, Xin, Razvan Bunescu, and Chang Liu. "Learning to rank relevant files for bug reports using domain knowledge." In Proceedings of the 22nd ACM SIGSOFT International Symposium on Foundations of Software Engineering, ACM, 2014, pp. 689-699. 

* Moreno, Treadway, Marcus, and Shen (2014) 提出了一种名为Lobster的技术，它使用在bug报告中发现的堆栈跟踪和软件的依赖关系图以及文本相似性来查找与bug报告相关的源文件。使用依赖关系图的直觉是，尽管堆栈跟踪中并不总是存在有bug的文件，但它们在结构上可能与堆栈跟踪中的源文件相关。Lobster结合Lucene工具给出的文本相似度评分和结构相似度评分(根据栈迹和依赖图计算)对源文件进行排序。他们评估了只使用包含堆栈跟踪的错误报告的方法，并得出结论，与只使用堆栈跟踪相比，使用堆栈跟踪可以提高性能Lucene'VSM.

* Ye et al. (2014) 提取六个特征，并通过这些特征的加权组合给源文件打分。他们试图通过将源代码文件的功能分解为方法、错误修复和代码更改历史，以及软件项目的API文档来利用领域知识。代码组件的API描述用于弥补bug报告和源文件之间的词法差异。他们在6个大型开源Java项目上评估了他们的系统，结果显示他们的方法在查找相关文件方面比以前的方法更好。在我们的方法中，我们主要集中于只使用错误报告和源文件的文本属性，而不深入使用其他可以从软件库和错误数据库中挖掘的信息;然而，我们将利用这些数据留给我们未来的工作。版本控制系统、问题跟踪器和许多其他存储库中可用的数据量随着时间不断增长。

* * Wang & Lo, 2014; Wang和Lo(2014)提出了结合历史数据、类似报告和结构信息的AmaLgam，以达到更高的定位相关错误文件的精度。AmaLgam在类似的报告组件中使用了BugLocator的SimiScore，在结构组件中使用了BLUiR的结构化检索。版本历史组件根据过去15天内每个组件的错误修正提交数量来评分文件。他们的方法评估的方式与BugLocator相同，并比较Sisman and Kak(2012)、BugLocator和BLUiR。除了ZXing项目中的MAP外，他们的结果与以前的方法更好或相等。

* Saha, Lease, Khurshid, & Perry, 2013; 现有的方法将源代码文件视为一个完整的单元，将bug报告视为一个纯文本，而类名和方法名等重要信息常常在相对大量的术语中丢失。为了克服这个问题，他们提出了采用结构化IR模型的BLUiR，并在可用的情况下利用bug相似数据。它们将源代码文件转换为其组成部分(例如，一个源代码文件被分成四组标识符:类名、方法名、变量名和注释)，而错误报告也被分成摘要和描述。然后，他们使用带有Okapi BM25评分的结构化IR来计算源文件部分和bug报告部分的八种组合之间的相似性，并将它们加起来形成最终分数，从而对源文件进行排序。他们在与BugLocator相同的项目数据集上评估BLUiR。结果显示，BLUiR匹配或超过了之前已有的bug定位工具。

* Sisman & Kak, 2013 他们提出了一个不需要用户进一步输入的bug定位查询重构框架。它试图用某些附加的术语来丰富用户的搜索查询，这些术语接近于从对初始查询作出响应的最高级别工件中获得的原始查询。他们的框架是在两个软件项目(Eclipse和Chrome web浏览器)上进行评估的，其中包含4000多个查询，这些查询都是用bug报告的标题构建的。

* Sisman and Kak (2012) 存储在版本控制系统中的源文件更改的历史数据是提高错误定位系统有效性的重要信息源。在一个基于ir的缺陷定位系统中使用源文件的版本历史，并展示了如何使用软件项目的版本历史来估计与项目的给定版本中的文件相关的缺陷倾向的先验概率。然后，他们在IR框架中使用这个概率来查找错误的原因。他们已经在NCSA Mosaic网页浏览器上评估了他们的系统。

* Zhou, Zhang, & Lo, 2012 BugLocator，它使用一个rVSM (rVSMScore)和类似的先前修复的bug报告(SimiScore)的综合得分来为新的bug报告排序相关的源文件。他们首先使用rVSM计算bug报告与源文件的相似度，然后给每个源文件一个相似度评分。然后，对于每个源代码文件，根据给定错误报告与旧错误报告的相似性，他们使用VSM计算一个分数。最后，他们使用一个单一的参数线性地组合他们的组件的分数，并根据这个最终的分数对源文件进行排名。BugLocator的有效性已经在四个开源项目的数据集上进行了评估，我们也使用这些项目来评估我们的方法。他们的结果表明，BugLocator优于以前存在的错误定位方法。我们在VSM相似度组件中采用了他们修改后的向量空间模型的变体，并使用来自bug报告和源文件的更有意义的术语来提高其有效性。在我们的方法中，我们还利用以前修复的错误报告来更好地为更新的错误报告定位错误文件，但是，我们在修复的错误报告组件中使用多标签分类算法，而不是使用简单的VSM相似性。

* Nguyen, Nguyen, Al-Kofahi, Nguyen, and Nguyen (2011) BugScout：一种基于主题的方法，试图缩小错误源文件的搜索空间。BugScout使用一种基于LDA的专门主题模型，它将技术方面（technical aspects）表示为bug报告和源文件的文本内容中的主题;然后通过共享的主题将错误报告和相应的错误文件关联起来。他们的系统有两个组成部分。s组件是源文件的模型，而b组件是扩展的用于bug报告的LDA模型，其中将bug报告建模为一个文档，该文档不仅受其自身的主题分布参数的影响，还受与该bug报告对应的bug源文件的主题分布参数的影响。为了进行排名，他们根据历史数据训练他们的模型，以估计新的bug报告的主题分布，并将其与所有源文件的主题分布进行比较。它们还赋予了在过去有更多缺陷的源文件更多的权重。他们对几个软件项目(包括Jazz、Eclipse、AspectJ和ArgoUML)的评估表明，在推荐列表为10个文件时，BugScout可以正确地推荐多达45%的有问题的文件。

* Lukins, Kraft, and Etzkorn (2008)  LDA-based 他们将他们的方法应用于三个案例研究(Eclipse、Mozilla和Rhino)，其中只有少量的bug报告。他们将他们的结果与基于潜在语义索引(LSI)的方法进行了比较，结果表明基于lda的方法至少和基于LSI的方法一样有效。



