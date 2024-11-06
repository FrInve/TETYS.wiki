# Topics Evolution That You See
TETYS (_Topics' Evolution That You See_) is an open-source topics explorer designed for quickly inspecting the content of large corpora of textual documents through an interactive web-based dashboard.

TETYS's primary goal is making exploring trends of topics, their emergence and evolution, an easy and interactive experience.

It is built on [BERTopic](https://maartengr.github.io/BERTopic/index.html) and [transformers](https://github.com/huggingface/transformers) for the extraction of the topics' information, and on [FastAPI](https://fastapi.tiangolo.com/), [Angularjs](https://angularjs.org/), and [Chart.js](https://www.chartjs.org/) for the interactive dashboard.

A first prototype based on the [COVID-19 Open Research Dataset](https://allenai.org/data/cord-19) is available [here](https://geco.deib.polimi.it/cortoviz). You can read the related publication [here](https://doi.org/10.1016/j.eswa.2024.124028).

Our advanced prototype, dedicated to exploring the [Sustainable Development Goals (SDGs)](https://sdgs.un.org/goals) of the United Nations is available [here](https://geco.deib.polimi.it/tetys/).

## Getting Started
The two components of TETYS, i.e., the data pipeline and the visualization dashboard, can be run separately. Before inspecting the topics with the dashboard, it is necessary to run the data pipeline with the desired corpus of documents.

### Prerequisites
We recommend running both components with Docker using the images available on [DockerHub](https://hub.docker.com/r/frinve/cortoviz/). Before continuing, make sure Docker is installed on your machine. If you do not have Docker, you can download and install it from the official Docker [website](https://www.docker.com/). The minimal Docker version required is 18.03.0.

We also included a `docker-compose.yaml` file that orchestrates the setup of multiple containers required for the components to function together seamlessly. Make sure Docker Compose is installed on your system. Installation instructions can be found [here](https://docs.docker.com/compose/install/).

For users who prefer to run the components without Docker, please refer to the [Advanced Usage Guide](wiki/Advanced-Usage-Guide) for detailed instructions on setting up and running the system manually.

#### Minimum Hardware
Depending on the Pre-trained Language Model chosen (varying from miniLMs to Large Language Models), a suitable machine capable of loading the language model in main memory and running all the heavily-parallelized operations is necessary. For minimal operativity on small datasets (less than ten thousand documents), we suggest a minimum of 32GB of RAM and a 12-core CPU.

#### Suggested Hardware
For bigger corpora of documents (more than ten thousand documents), we suggest running the data pipeline on machines with higher amounts of RAM and server-grade CPUs.
For reference, the data pipeline of our [CORToViz](http://gmql.eu/cortoviz) prototype, which was based on a BERT-like language model (NOT an LLM), has been run on a machine with 380GB of RAM and a 56-core Intel Xeon E5-2660 CPU for about 20 hours.

For LLMs, which are supported through the [transformers](https://github.com/huggingface/transformers), we suggest running the data pipeline on a machine with a suitable GPU for the task. For reference, we ran similar experiments using [Mistral](https://arxiv.org/abs/2310.06825)-based LLMs with an NVIDIA A100 GPU 40GB. 

To host the dashboard, based on our experience, this requirement is not necessary and it is sufficient to use a machine with enough RAM to load the Pretrained Language Model and run the inference in CPU.


### Preparing the data
Before feeding your corpus of documents to the TETYS data pipeline, ensure that your dataset is structured according to the following requirements:
- The dataset is in *comma-separated values* (.csv) format, with the character `','` as column delimiter.
- The dataset file name is `input_data.csv`.
- Columns with pieces of free text that include commas are enclosed in double caps `"`.
- The column for which you desire to extract the topics has been renamed as `full_text`.
- The column with the dates or timestamps, which you desire to model the topics after, has been renamed as `date` and it respects the [ISO 8601](https://it.wikipedia.org/wiki/ISO_8601) format, *E.G., YYYY-MM-DD*
- A column `identifier` exists and provides a unique identifier for each document.

Additionally, you might include these optional columns to enrich the analysis:
- `authors`, to display the author or creator associated with each document in the dashboard.
- `title`, the title or headline associated with each entry.
- `rest_of_text`, with text or content apart from the title.

Ensuring your dataset conforms to these guidelines is necessary to guarantee the correct ingestion and analysis of your data with the TETYS pipeline.
For other custom preprocessing steps or more advanced transformations, refer to the [Advanced Data Preparation](https://github.com/FrInve/TETYS/wiki/Advanced-Usage-Guide#advanced-data-preparation) section of the Usage Guide.

After cloning this repository on your machine, **place the dataset `input_data.csv` into `pipeline/data/raw`.**

## Basic Usage
### Run with docker-compose
A `docker-compose.yaml` file for orchestrating both the data pipeline and the dashboard is available in the repository's root.

1. Open a terminal inside the cloned repository
```bash
cd TETYS
```

2. Start the data pipeline with
```bash
docker-compose up -d pipeline
```

3. Wait for the data pipeline to complete the extraction of the topics.
4. After the conclusion of the topics' extraction, which is noticed by the presence of a .log file `YYYY-MM-DD-COMPLETED.log` in the `/logs` directory, start the dashboard with the following command:
```bash
docker-compose up -d dashboard
```
5. The TETYS dashboard will be available at [http://127.0.0.1:8088](http://127.0.0.1:8088).

Check the [Advanced Usage Guide](wiki/Advanced-Usage-Guide) page for more configuration options, such as changing the port number or updating the [Project]()'s info.

## Contributing

**We welcome contributions from the community to enhance the capabilities and reach of TETYS!**

Whether you are fixing bugs, adding new features, improving documentation, or optimizing performance, your input is valuable. Please ensure your contributions align with our project goals and coding standards.
 
When submitting a pull request, provide a clear description of the changes and the problem they address. Additionally, include any relevant tests to verify the functionality. By contributing, you agree that your contributions will be licensed under the BSD 3-clause license, maintaining the project's commitment to open and free academic research.

**Thank you for your support and collaboration!**

## License, Attribution and Acknowledgements

This project is released under an open-source [license](https://github.com/FrInve/TETYS/blob/main/LICENSE) and adheres to the FAIR principles of science (Findable, Accessible, Interoperable, Reusable).

Topics Evolution That You See (TETYS) is a beneficiary of the NGI Search 2nd Call. NGI Search is within the EU programme HORIZON-CL4-2021-HUMAN-01; it has received funding from the European Union’s Horizon Europe research and innovation programme under the grant agreement n. 101069364 and it is framed under Next Generation Internet Initiative.


<img src="https://www.ngisearch.eu/download/FlamingoThemes/NGISearch2/NGISearch_logo_tag_icon.svg?rev=1.1" width="300">

<br>
<br>

<!--<img src="https://upload.wikimedia.org/wikipedia/commons/b/b7/Flag_of_Europe.svg" width="150">-->
<img src="https://github.com/user-attachments/assets/a3283b38-f8d9-4ff8-965c-541229484232" width="150">


<!-- Acknowledgements of other contributors -->

## Citation

Please, consider citing this work in your research as:

Invernici, F., Curati, F., Jakomov, J., Samavi, A., & Bernasconi, A. (2024). Capturing research literature attitude towards Sustainable Development Goals: an LLM-based topic modeling approach. 
arXiv preprint arXiv:2411.02943. [https://arxiv.org/abs/2411.02943](https://arxiv.org/abs/2411.02943)

```bibtex
@article{invernici2024capturing,
  title={Capturing research literature attitude towards Sustainable Development Goals: an LLM-based topic modeling approach},
  author={Invernici, Francesco and Curati, Francesca and Jakimov, Jelena and Samavi, Amirhossein and Bernasconi, Anna},
  journal={arXiv preprint arXiv:2411.02943},
  year={2024}
}
```

Bernasconi, A., Invernici, F., & Ceri, S. (2024). TETYS: Towards the Next-Generation Open-Source Web Topic Explorer. In CEUR WORKSHOP PROCEEDINGS (Vol. 3692, pp. 26-33). CEUR-WS. [https://ceur-ws.org/Vol-3692/paper4.pdf](https://ceur-ws.org/Vol-3692/paper4.pdf)

```bibtex
@inproceedings{bernasconi2024tetys,
  title={TETYS: Towards the Next-Generation Open-Source Web Topic Explorer},
  author={Bernasconi, Anna and Invernici, Francesco and Ceri, Stefano and others},
  booktitle={CEUR WORKSHOP PROCEEDINGS},
  volume={3692},
  pages={26--33},
  year={2024},
  organization={CEUR-WS}
}
```

Invernici, F., Bernasconi, A., & Ceri, S. (2024). Exploring the evolution of research topics during the COVID-19 pandemic. Expert Systems with Applications, 252, 124028. [https://doi.org/10.1016/j.eswa.2024.124028](https://doi.org/10.1016/j.eswa.2024.124028)

```bibtex
@article{invernici2024exploring,
  title={Exploring the evolution of research topics during the COVID-19 pandemic},
  author={Invernici, Francesco and Bernasconi, Anna and Ceri, Stefano},
  journal={Expert Systems with Applications},
  volume={252},
  pages={124028},
  year={2024},
  publisher={Elsevier}
}
```