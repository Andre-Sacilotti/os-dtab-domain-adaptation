<br />
<p align="center">
  
  <h3 align="center"><strong><br>Balancing Known and Unknown in Open-Set
Domain Adaptation via Attention</strong></h3>

  <p align="center">
      <a href="https://scholar.google.com/citations?user=xBquKMgAAAAJ" target='_blank'>André Sacilotti</a><sup>1</sup>&nbsp;&nbsp;
      <a href="https://scholar.google.com/citations?user=VSc_vDMAAAAJ" target='_blank'>Jurandy Almeida</a><sup>2</sup>&nbsp;&nbsp;
</p>
    <br>
  <sup>1</sup>University of São Paulo&nbsp;&nbsp;
  <sup>2</sup>Federal University of São Carlos&nbsp;&nbsp;
  </p>
</p>

<p align="center">
 <a href="https://sibgrapi.sbc.org.br/2025/index.php/wuw/" target='_blank'><b>Accepted at SIBGRAPI-WUW 2025</b></a>
</p>

<p align="center">
  <a href="" target='_blank'>
    <img src="https://img.shields.io/badge/Paper (Soon)-%F0%9F%93%83-firebrick"> 
  </a>
  

  <a href="" target='_blank'>
    <img src="https://visitor-badge.laobi.icu/badge?page_id=Andre-Sacilotti.transferattn-project-code">
  </a>
</p>

</p>

## About

OS-DTAB is a plug-and-play Vision Transformer (ViT) attention block for open-set unsupervised domain adaptation (OS-UDA) in video action recognition and introduces dual information-bottleneck losses to align shared classes and separate unknowns, achieving state-of-the-art HOS on HMDB↔UCF."

<strong>OS-DTAB Overview</strong> 
<img src="images/osDTAB-1.png" width="50%">

## Dataset Preparation

We provide the extracted features used in all experiments. The datasets must be extracted in the folder "{root_path}/dataset"

| Dataset | URL | 
| :-: | :-: |
| UCF101 | [Download Data](https://www.crcv.ucf.edu/data/UCF101/UCF101.rar) |
| HMDB51 | [Download Data](http://serre-lab.clps.brown.edu/wp-content/uploads/2013/10/hmdb51_org.rar) |


## Getting Started

First, you might need to create the conda environment as following:

```shell
conda env create --file enviroment.yml
```

After that, you can run the experiments:

```shell
bash run.sh
```


## TODO List

- [ ] Code release.




## Citation

If you find OS-DTAB useful for your work please consider citing:

```bibtex
soon
```

## License

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/80x15.png" /></a>
<br />
This work is under the <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>.
