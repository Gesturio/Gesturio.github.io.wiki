Welcome to the Gesturio.github.io wiki!

## Introduction
Данный алгоритм распознавания жестов, в терминах машинного обучения, является задачей классификации через поиск ближайшего соседа.

Первый этап распознавани - перевод данный их пространства входных данных в пространство признаков (transformation from Input space to Feature space). Данная трансформация основана на класической моделе руки с 27 степенями свободы (degree of freedom), в данной работе используются 23 (4 для определения ориентации ладони и 19 для конфигурации пальцев).

![model](https://dl.dropboxusercontent.com/u/54823528/model.png)

## Feature space
Для каждого жеста было произведено порядка 50 измерений степеней свободы. По полученным данным были расчитаны Математическое ожидание (Expected value) и среднеквадратическое отклонение (Standard deviation) каждой степени свободы для каждого жеста.

![computing](https://dl.dropboxusercontent.com/u/54823528/LP-graph.png)

![Compute](https://dl.dropboxusercontent.com/u/54823528/c.png)

## Recognition
Для поиска ближайшего соседа я использовал несколько различных меотдов и метрик, таких как: Euclidean distance, L1 distance, Correlation, Cosine similarity, custom function based on Gaussian function and Fuzzy set theory.

Своя функция выглядит следующим образом

![Fuzzy](https://dl.dropboxusercontent.com/u/54823528/mmmm.png) 

![А](https://dl.dropboxusercontent.com/u/54823528/f.png)

![M](https://dl.dropboxusercontent.com/u/54823528/m.png)

## Result

Испытания показали, что function based on Gaussian function показала наилучшию надежность распознавания

![Result](https://dl.dropboxusercontent.com/u/54823528/gr.png)