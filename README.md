UC Merced Image Retrieval Evaluation Using RemoteCLIP
1. Dataset and Evaluation Metrics
1.1 Dataset
The UC Merced database contains 2,100 images across 21 classes.
Each class contains 100 images.
All retrieval methods use the same pretrained RemoteCLIP model.
Top-K refers to the first K images returned by the retrieval system.
1.2 Evaluation Metrics

We evaluate image retrieval performance using three metrics:

Precision: The proportion of retrieved images belonging to the requested class.
Recall: The proportion of the requested class's 100 images successfully retrieved.
F1-score: The harmonic mean of precision and recall.

The metrics are calculated as follows:

𝑃
𝑟
𝑒
𝑐
𝑖
𝑠
𝑖
𝑜
𝑛
=
𝑇
𝑃
𝐾
𝑅
𝑒
𝑐
𝑎
𝑙
𝑙
=
𝑇
𝑃
100
𝐹
1
=
2
×
𝑃
𝑟
𝑒
𝑐
𝑖
𝑠
𝑖
𝑜
𝑛
×
𝑅
𝑒
𝑐
𝑎
𝑙
𝑙
𝑃
𝑟
𝑒
𝑐
𝑖
𝑠
𝑖
𝑜
𝑛
+
𝑅
𝑒
𝑐
𝑎
𝑙
𝑙

Where:

TP represents the number of relevant images retrieved.
K represents the number of retrieved images.
1.3 Understanding Top-K Results
Top-100: Precision, recall, and F1 are equal because both the retrieved set and the relevant set contain 100 images.
Top-200: The maximum possible precision is 0.500 and the maximum F1-score is approximately 0.667.
Top-500: The maximum possible precision is 0.200 and the maximum F1-score is approximately 0.333.

Therefore, decreasing precision and F1-scores as K increases do not necessarily indicate worse retrieval performance. These changes reflect the mathematical limits imposed by the increasing retrieval set size.

2. Mean Scores Across 21 Classes

This section compares the average precision, recall, and F1-scores across all 21 class queries for each method and retrieval cutoff.

Margin reranking performs best at all three retrieval cutoffs for the selected configuration.
At Top-100, margin reranking achieves an F1-score of 0.941, compared with 0.872 for the baseline.
Descriptive rewriting and planned subqueries perform below the baseline overall.
As K increases, recall rises because more relevant images are included, while precision decreases because the returned set contains more irrelevant images.
2.1 Overall Performance Comparison
Method	Top-K	Precision	Recall	F1
Baseline	100	0.872	0.872	0.872
Baseline	200	0.491	0.981	0.654
Baseline	500	0.200	0.999	0.333
Descriptive rewrite	100	0.796	0.796	0.796
Descriptive rewrite	200	0.464	0.927	0.618
Descriptive rewrite	500	0.197	0.986	0.329
Planned subqueries	100	0.800	0.800	0.800
Planned subqueries	200	0.470	0.941	0.627
Planned subqueries	500	0.199	0.997	0.332
Margin rerank (750, 1.0)	100	0.941	0.941	0.941
Margin rerank (750, 1.0)	200	0.497	0.995	0.663
Margin rerank (750, 1.0)	500	0.200	1.000	0.333
3. Baseline Method
3.1 Method Description

The baseline uses one short query per class, such as:

a photo of {classname}.

Images are ranked directly according to their similarity to the query.
No additional query expansion or reranking is applied.
These results provide the reference against which the other methods are compared.
3.2 Top-100 Per Class

This table measures how effectively the baseline places the correct images within the first 100 results.

Beach and chaparral achieve perfect retrieval.
Baseball diamond and tennis court achieve 0.990.
Freeway and runway are the weakest classes, with scores of 0.470 and 0.580, respectively.
The mean score of 0.872 indicates strong overall retrieval, with difficulty concentrated in certain classes.
Class	Precision	Recall	F1
Agricultural	0.950	0.950	0.950
Airplane	0.860	0.860	0.860
Baseball diamond	0.990	0.990	0.990
Beach	1.000	1.000	1.000
Buildings	0.880	0.880	0.880
Chaparral	1.000	1.000	1.000
Dense residential	0.710	0.710	0.710
Forest	0.840	0.840	0.840
Freeway	0.470	0.470	0.470
Golf course	0.950	0.950	0.950
Harbor	0.960	0.960	0.960
Intersection	0.970	0.970	0.970
Medium residential	0.890	0.890	0.890
Mobile home park	0.910	0.910	0.910
Overpass	0.920	0.920	0.920
Parking lot	0.800	0.800	0.800
River	0.940	0.940	0.940
Runway	0.580	0.580	0.580
Sparse residential	0.870	0.870	0.870
Storage tanks	0.830	0.830	0.830
Tennis court	0.990	0.990	0.990
3.3 Top-200 Per Class

This table shows whether relevant images missed in the first 100 results appear within the first 200.

Mean recall increases to 0.981, meaning the baseline retrieves approximately 98.1% of relevant images on average.
Many classes achieve complete recall.
Freeway remains lower at 0.850, while runway reaches 0.920.
Precision is approximately 0.500 for classes with complete recall because only 100 of the 200 returned images can be relevant.
Class	Precision	Recall	F1
Agricultural	0.500	1.000	0.667
Airplane	0.500	1.000	0.667
Baseball diamond	0.500	1.000	0.667
Beach	0.500	1.000	0.667
Buildings	0.490	0.980	0.653
Chaparral	0.500	1.000	0.667
Dense residential	0.470	0.940	0.627
Forest	0.495	0.990	0.660
Freeway	0.425	0.850	0.567
Golf course	0.500	1.000	0.667
Harbor	0.500	1.000	0.667
Intersection	0.495	0.990	0.660
Medium residential	0.495	0.990	0.660
Mobile home park	0.500	1.000	0.667
Overpass	0.500	1.000	0.667
Parking lot	0.500	1.000	0.667
River	0.500	1.000	0.667
Runway	0.460	0.920	0.613
Sparse residential	0.490	0.980	0.653
Storage tanks	0.485	0.970	0.647
Tennis court	0.500	1.000	0.667
3.4 Top-500 Per Class

This table examines retrieval coverage within the first 500 results.

The baseline retrieves all 100 relevant images for 19 of the 21 classes.
Freeway and runway each retrieve 99 relevant images, giving recall of 0.990.
Mean recall reaches 0.999.
Almost all relevant images are found, although some are ranked too low to appear at smaller K values.
Class	Precision	Recall	F1
Agricultural	0.200	1.000	0.333
Airplane	0.200	1.000	0.333
Baseball diamond	0.200	1.000	0.333
Beach	0.200	1.000	0.333
Buildings	0.200	1.000	0.333
Chaparral	0.200	1.000	0.333
Dense residential	0.200	1.000	0.333
Forest	0.200	1.000	0.333
Freeway	0.198	0.990	0.330
Golf course	0.200	1.000	0.333
Harbor	0.200	1.000	0.333
Intersection	0.200	1.000	0.333
Medium residential	0.200	1.000	0.333
Mobile home park	0.200	1.000	0.333
Overpass	0.200	1.000	0.333
Parking lot	0.200	1.000	0.333
River	0.200	1.000	0.333
Runway	0.198	0.990	0.330
Sparse residential	0.200	1.000	0.333
Storage tanks	0.200	1.000	0.333
Tennis court	0.200	1.000	0.333
4. Descriptive Rewrite Method
4.1 Method Description

This method replaces each short class query with a longer description containing visual features.

For example:

The freeway query mentions a wide multilane highway.
Other queries include additional visual characteristics to describe their respective classes.

These experiments test whether providing more descriptive information improves retrieval.

4.2 Top-100 Per Class

This table shows how the longer queries affect the first 100 results.

Some classes improve over the baseline, including airplane, mobile home park, and parking lot.
However, several classes decline substantially:
Sparse residential falls from 0.870 to 0.300.
Buildings falls from 0.880 to 0.560.
Freeway falls from 0.470 to 0.180.
These decreases reduce the overall mean score to 0.796.

This demonstrates that descriptive queries do not improve retrieval consistently.

Class	Precision	Recall	F1
Agricultural	0.940	0.940	0.940
Airplane	0.900	0.900	0.900
Baseball diamond	1.000	1.000	1.000
Beach	0.990	0.990	0.990
Buildings	0.560	0.560	0.560
Chaparral	0.990	0.990	0.990
Dense residential	0.590	0.590	0.590
Forest	0.830	0.830	0.830
Freeway	0.180	0.180	0.180
Golf course	0.940	0.940	0.940
Harbor	0.960	0.960	0.960
Intersection	0.950	0.950	0.950
Medium residential	0.770	0.770	0.770
Mobile home park	0.980	0.980	0.980
Overpass	0.870	0.870	0.870
Parking lot	0.880	0.880	0.880
River	0.760	0.760	0.760
Runway	0.590	0.590	0.590
Sparse residential	0.300	0.300	0.300
Storage tanks	0.800	0.800	0.800
Tennis court	0.940	0.940	0.940
4.3 Top-200 Per Class

This table checks whether expanding the returned set recovers the relevant images missed by descriptive rewriting.

Mean recall reaches 0.927, below the baseline's 0.981.
Freeway remains particularly weak, with recall of 0.370.
Sparse residential reaches 0.610.
Dense residential reaches 0.810.

The results show that many relevant images remain outside the first 200 positions for these classes.

Class	Precision	Recall	F1
Agricultural	0.500	1.000	0.667
Airplane	0.500	1.000	0.667
Baseball diamond	0.500	1.000	0.667
Beach	0.500	1.000	0.667
Buildings	0.430	0.860	0.573
Chaparral	0.500	1.000	0.667
Dense residential	0.405	0.810	0.540
Forest	0.495	0.990	0.660
Freeway	0.185	0.370	0.247
Golf course	0.500	1.000	0.667
Harbor	0.500	1.000	0.667
Intersection	0.495	0.990	0.660
Medium residential	0.495	0.990	0.660
Mobile home park	0.500	1.000	0.667
Overpass	0.500	1.000	0.667
Parking lot	0.500	1.000	0.667
River	0.490	0.980	0.653
Runway	0.465	0.930	0.620
Sparse residential	0.305	0.610	0.407
Storage tanks	0.475	0.950	0.633
Tennis court	0.495	0.990	0.660
4.4 Top-500 Per Class

This table evaluates how much of each class the descriptive queries recover within 500 results.

Most classes achieve complete recall.
Freeway retrieves only 71 of its 100 relevant images# uc_merced_remoteclip
