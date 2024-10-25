# Advanced Pipeline Usage
This guide covers advanced usage of the data pipeline and how to customize its components.

Check the phases of data pipeline in the overview below to understand what are the options that you can configure.

The data pipeline source code is located in `pipeline/src/python` and all this guide assumes that you are located in the aforementioned directory, which can be achieved with:
```bash
cd pipeline/src/python
```

This guide currently supports only executing the Data Pipeline in a UNIX-like environment (macOS and GNU/Linux). It is recommended to have a working Python >=3.10 installation available on the target machine.
## Preparing a Python virtual environment
To run the Data Pipeline locally on your machine, also for development purposes, it is recommended to create a virtual environment. Follow the steps below to create a Python virtual environment using Python, install the necessary dependencies from a `requirements.txt` file, and activate the environment.

1. From the data pipeline directory, create a virtual environment named `.venv` by running the following command:
```bash
python -m venv .venv
```
2. Activate the virtual environment
```bash
source .venv/bin/activate
```
3. With the virtual environment activated (your command prompt should be prefixed with `(.venv)`, install the required dependencies listed in the `requirements.txt` file. Run the following command:
```bash
pip install -r requirements.txt
```
4. Save the version numbers of the libraries installed in your environment to a `my_requirements.txt` file. This will be useful to recreate an appropriate environment for your topic model on other machines or in other contexts, since the topic models are saved via [*pickle*](https://docs.python.org/3.10/library/pickle.html). Otherwise, with different versions, **your topic model will be inaccessible and all its content lost**.
```bash
pip freeze > my_requirements.txt
```
Use this file `my_requirements.txt` instead of `requirements.txt` to create other environments for your pre-trained models.
5. When you are done with the data pipeline, deactivate your environment by running:
```bash
deactivate
```

This will return you to your system’s default Python environment.

## Data Pipeline Overview

The data pipeline consists of three stages that ensure that the data is properly prepared, modeled, and analyzed. Below is an overview of each stage and the corresponding scripts used in the process. It is assumed that you have already completed the data collection, and the raw dataset is ready for processing in `data/raw/`.

### Data Preparation
In the preparation phase, the raw dataset undergoes cleaning and preprocessing to ensure it is suitable for mining the topics and their trends. This phase is crucial for removing any inconsistencies, missing values, and irrelevant metadata and records that could affect the subsequent steps. 
For example, you can select documents in preferred languages ​​or that were published in a certain date range.

The `1-data_cleaning.py` script is responsible for this task of data preparation. It loads the raw dataset as a Pandas DataFrame and performs the requested transformations. The cleaned dataset is then saved as a Parquet file at `data/processed/metadata_clean.parquet`.

After loading the appropriate python environment, run the data preparation script with:
```bash
python 1-data_cleaning.py
```
Logging information about the transformations in progress and their execution time will be available in the standard output of your shell.

See Section [Advanced Data Preparation](https://github.com/FrInve/TETYS/wiki/Advanced-Usage-Guide#advanced-data-preparation) for adapting the script to your use case.
### Hyperparameter Optimization
The hyperparameter optimization stage involves determining the optimal parameters for the topic model and its underlying stack of sub-models to ensure the best performance over the input dataset.

#### Rationale
To understand why this Hyperparameter Optimization stage is necessary, it is useful to briefly introduce the principles on which the temporal topic models are generated.
The process involves deep learning-based models and the measure of semantic similarity between documents to identify the topics. Then, for each topic, a textual representation that summarize the object of the topic is generated.

More in detail, the textual documents are transformed with a pre-trained language model into fixed-length vectors, i.e., vector embeddings. These vectors are a numerical representation of the manifold of the input documents. The *topic modeling* process aim to **identify groups of semantically similar documents** within this manifold.
This task is called clustering, which is implemented here with the HDBSCAN algorithm. To improve the performance of this algorithm, and to avoid the infamous [*curse of dimensionality*](https://en.wikipedia.org/wiki/Curse_of_dimensionality), it is suggested to perform a compression phase, to reduce the dimensionality of the embedding space (i.e., from the typical 768 dimensions of BERT-produced embeddings to at most some tens). The compression is performed with UMAP.

Both UMAP and HDBSCAN present numerous parameters that must be carefully chosen to obtain *good* topics, i.e., different from each other, consistent, and with a clear semantic area. While the manual selection is possible, it is not preferable nor recommended. In the data pipeline, the tuning of this parameters is performed automatically by a grid search within a minimal parameter space that has been shaped during our experiments.

To get a deeper understanding on the mechanisms of these algorithms, please refer to their official documentation: [How UMAP works](https://umap-learn.readthedocs.io/en/latest/how_umap_works.html), [Parameters Selection for HDBSCAN](https://hdbscan.readthedocs.io/en/latest/parameter_selection.html).
### Configuration and Running
The Hyperparameter Optimization phase is split into two scripts. The `2-embeddings.py` scripts transforms the clean dataset into vector embeddings and the `3-grid_validation.py` script performs the actual hyperparameter tuning via grid search.
#### Choosing an embedding model
Pretrained language models optimized for encoding text into embeddings come in all shapes and sizes. 
It is possible to set the preferred language model at line 27 of `2-embeddings.py`:
```python
# Load model
embedding_model = SentenceTransformer(
    "[sentence_transformer_repo/]model_checkpoint"
)
```
Using the [SentenceTransformer](https://sbert.net/) library gives access to a huge plethora of pretrained language models. We recommend to check the library's documentation to understand what are the latest available models. Useful examples can be found in the [Semantic Search Models](https://sbert.net/docs/sentence_transformer/pretrained_models.html#semantic-search-models) section, where models trained to detect semantic similarity are listed.

Another useful resource for language model discovery, and in particular for large language models, is the HuggingFace's  [Massive Text Embedding Benchmark (MTEB) Leaderboard](https://huggingface.co/spaces/mteb/leaderboard). Here, language models are benchmarked in different tasks (E.G. Classification, Clustering, Retrieval, ...) with datasets from different domains (scientific papers, news, social media posts, ecommerce reviews, ...) and in different languages. 
For the purposes of the data pipeline, we suggest to consult the "Clustering" tab of the leaderboard and select one of the top-scoring models and use them through the `SentenceTransformer` library.

After you have selected the most suitable model, it is recommended to run the script `2-embeddings.py` with 
```bash
python 2-embeddings.py
```
to transform all the documents contained in the cleaned dataset into vector embeddings.
Logging information will be displayed on the standard output, but will also be available under `logs/embeddings.log`.

After that, your dataset will be ready for the automatic hyperparameters tuning step.
### UMAP and HDBSCAN tuning
The tuning of the hyperparameters is driven by the [DBCV](https://github.com/christopherjenness/DBCV) score, a validation score for density-based clustering algorithms. This score ranges from -1 (worst) to 1 (best) and indicates the goodness of a clustering model, i.e. that it does not present degenerate, excessively unbalanced clusters or over-divided clusters. 

The minimum list of hyperparameters that we suggest to tune is:
- For UMAP:
	-  `n_neighbors` - ranging from 2 (faster, but ignore global structure) to 50 (slower, but consider global structure)
	- `min_dist` - ranging from 0.0 to 0.5 at step of 0.05.
	- `n_components` - ranging from 3 to 100. It is the target number of dimensions that the vector embeddings will be projected (compressed) to.
- For HDBSCAN:
	- `min_samples`- ranging from 10 to 100. It is related to the density of the cluster.
	- `min_cluster_size` - ranging from 100 up to several thousands, depending on the size of cleaned dataset. We suggest not to exceed 10% of the size of the dataset for the maximum possible value.
	- `cluster_selection_method`- one between `'eom'`and `'leaf'`. It changes how the unseen samples are integrated in the clusters during the execution.

It is possible to set the preferred values for this grid in the dictionary `param_grid` in `3-grid_validation.py` script.
```python
    param_grid = {
        "umap__n_neighbors": [],
        "umap__min_dist": [],
        "umap__n_components": [],
        "hdbscan__min_samples": [],
        "hdbscan__min_cluster_size": [],
        "hdbscan__cluster_selection_method": ["eom","leaf"],
        "hdbscan__metric": ["euclidean"],
    }
```

The other relevant setting for this script is the size of the sampled dataset used in the grid search procedure. By default, the size is set to 25% of the cleaned dataset.
It is possible to change this value at the line
```python
        mask = np.random.choice([False, True], len(embeddings), p=[0.75, 0.25])
```
by changing the list for p to `[1-sampled_fraction, sampled_fraction].
Setting `sampled_fraction` to 0 means that no data is used in the grid search, while 1 means that all data is used in the procedure. We suggest to keep this number between 0.10 and 0.5, according to the size of the cleaned dataset and to the availability of computational resources (and *time*!).

After that, it is possible to run the `3-grid_validation.py` script with the command
```bash
python 3-grid_validation.py
```

The script will explore the grid of hyperparameters and evaluates their performance to identify the best combination. The results of the hyperparameter search (the DBCV score and the parameters used to score that combination) are displayed on the standard output and saved to `logs/clustering.log`.

In this way, all the hyperparameters are finely tuned and we are ready to fit the dynamic topic model to the whole dataset.

*Please note that we are currently researching more efficient ways to do hyperparameter optimization and these will be integrated into the pipeline soon.*

### Fitting the topic model
To finally fit the topic model to the cleaned dataset, it is necessary to report the configuration of the best hyperparameters for the embedding model, the UMAP model, and the HDBSCAN model,  in the script `4-bertopic_model.py`, in the `create_model()` method.

We suggest to keep the configuration of steps that take care of the extraction of the textual representation for each topic as they are in the script:
```python
    vectorizer_model = CountVectorizer(
        stop_words="english", token_pattern="(?u)\\b[\\w-]+\\b"
    )

    # Step 5 - Create topic representation
    ctfidf_model = ClassTfidfTransformer(reduce_frequent_words=True)

    # Step 6 - (Optional) Fine-tune topic representations with
    # a `bertopic.representation` model
    representation_model = KeyBERTInspired()
```
It is possible to change the `CountVectorizer` configuration for extracting more complex patterns of text from the documents.

For additional configurations and representation models, we suggest you to check the BERTopics documentation [page](https://maartengr.github.io/BERTopic/getting_started/multiaspect/multiaspect.html), which is updated often with the newest techniques. 

After setting all the parameters, run the script with
```bash
python 4-bertopic_model.py
```

The fitted model will be available at `models/BERTopic_model`.

### Dynamic Modeling
After fitting the topic model, it is possible to extract time-series data from the dynamic topic model, and explore the insights on how the identified topics evolve over time.

In particular, the `5-dynamic_model.py` script extracts time series data from the dynamic topic model by specifying the number of bins.

The extracted time-series data provides a temporal view of the topic distributions, offering valuable insights into their evolution over time, which can be visualized with the TETYS dashboard.

Just run the script with
```bash
python 5-dynamic_model.py [--bins NO_OF_BINS]
```
It is possible to specify with `--bins` the number of bins into which you want to divide the time period that spans in the dataset. Otherwise, the number of bins will be automatically selected so that each bin will have a default size of one week.

## Visualising the dynamic topic model with the TETYS dashboard
After generating the dynamic topic model, you can export it to the dashboard by moving the directories `models/` and `data/processed/` to `dashboard/src/python`.

Launch the pipeline with
```bash
streamlit run topic_search.py --port 8081
```
After few seconds, the dashboard will be ready to explore the topics and their temporal trends at [http://127.0.0.1:8081](http://127.0.0.1:8081).


## Advanced Data Preparation
The intent of this section is to highlight the pattern used in the script `1-data_cleaning.py`.
In the script, all transformations are applied via Pandas `.pipe()` methods, which makes it easily extendable and rearrangeable for any possible dataset.
```python
df_clean = (
        df.pipe(prep.start_pipeline)
        .pipe(prep.remove_nas)
        .pipe(prep.remove_incomplete_dates)
        .pipe(prep.remove_duplicates)
        .pipe(prep.convert_datetime)
        .pipe(prep.select_time_window)
        .pipe(prep.add_full_text)
    )
```
Note that all the transformation methods called here are part of a module, `preprocess`, which is available in `pipeline/src/python/src/preprocess.py`.

All these methods, and therefore also those that you will write to suit your needs, take as parameter a Pandas DataFrame that has to be transformed and return a DataFrame object with the applied transformation.
```python
@df_info
def remove_nas(df):
    df = df[
        df.title.notna()
        & df.abstract.notna()
        & df.doi.notna()
        & df.publish_time.notna()
    ]
    return df
```
For instance, this method `remove_nas()` removes all the rows that have NAs in any column among `title`, `abstract`, `doi`, and `publish_time`, and return the cleaned DataFrame.

Also note that a decorator `@df_info` is available for the DataFrame transformation methods. This decorator prints the time spent applying the transformation, the name of the method, the shape of the DataFrame, the columns, and the indexes.
Just import it by:
```python
from src.utils import df_info
```
