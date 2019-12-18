To test that BiSCoT runs correctly on your system, you can download this tarball : [data.tar.gz](http://www.genoscope.cns.fr/externe/plants/data_BiSCoT/data.tar.gz)
This archive contains :
 - the rel5 of the NA12878 genome by the Whole Human Genome Sequencing Project ([link](https://github.com/nanopore-wgs-consortium/NA12878/blob/master/Genome.md))
 - one CMAP file per enzyme for contigs
 - one CMAP file for the anchor
 - one key file
 - one xmap file

All these files (except for the contigs) were generated during a Bionano scaffolding thanks to the maps ([BsPQI map](http://bnxinstall.com/publicdatasets/v3/NA12878_BSPQI_pipeline_results.tar.gz) and [DLE map](http://bnxinstall.com/publicdatasets/DLS/20180413_NA12878_S3_compressed.tar.gz)) that we downloaded from the Bionano Genomics website ([link](https://bionanogenomics.com/library/datasets/)).

The steps indicated below can also be used to reproduce the results we obtained in the article on the three plant genomes by using these download links:
* [Brassica rapa](http://www.genoscope.cns.fr/externe/plants/data_BiSCoT/data_Brapa.tar.gz)
* [Brassica oleracea](http://www.genoscope.cns.fr/externe/plants/data_BiSCoT/data_Boleracea.tar.gz)
* [Musa schizocarpa](http://www.genoscope.cns.fr/externe/plants/data_BiSCoT/data_Mschizocarpa.tar.gz)

## Data retrieval

Create a `data` folder, download and decompress the files:
```
mkdir BiSCoT_test
cd BiSCoT_test

mkdir data
cd data
wget http://www.genoscope.cns.fr/externe/plants/data_BiSCoT/data.tar.gz
tar -xzf data.tar.gz

cd ..
```

## Execution of BiSCoT
Activate the virtualenv:

    source BISCOT_INSTALL_DIR/venv/bin/activate

Verify that BLAT is in your $PATH:

    which blat

If BLAT isn't in your $PATH, add it:

    export PATH=Path/To/Blat:$PATH

Launch BiSCoT:
```
biscot.py --cmap-ref data/NA12878_nanopore_human_genome_consortium.fasta.cut_CTTAAG_GCTCTTC_0kb_0labels_NGS_contigs_HYBRID_Export_r.cmap \\
    --cmap-1 data/E_CTTAAG_Q_NGScontigs_A_HYBRID_q.cmap \\
    --cmap-2 data/E_GCTCTTC_Q_NGScontigs_A_HYBRID_q.cmap \\
    --key data/NA12878_nanopore_human_genome_consortium.fasta.cut_CTTAAG_GCTCTTC_0kb_0labels_key.txt \\
    --xmap data/NA12878_nanopore_human_genome_consortium.fasta.cut_CTTAAG_GCTCTTC_0kb_0labels_NGS_contigs_HYBRID_Export.xmap_sorted.xmap \\
    --contigs data/albacore_canu_wtdbg_nanopolish2.fasta \\
    --output BiSCoT_results
```

Exit the virtualenv:

    deactivate

## Results
If everything went as expected and you followed the command line above, results should be inside the folder `BiSCoT_results`. Inside, you will find a `scaffolds.agp` file describing changes to contigs and a `scaffolds.fasta`file.

If you encounter any problem when running or installing BiSCoT or just want to ask for a improvement in the software, please file an issue [here](https://github.com/institut-de-genomique/biscot/issues/new).
