all this file and paths are on the 42 server

# all correlations file path (these are all merged correlations)
for falciparum - /storage/madhu/chintamani/chintamanid/new_merged_output_falciparum_*.csv
for other species - /storage/madhu/chintamani/chintamanid/new_merged_correlations/new_merged_output_*.csv
as for the correlations we have used the NCBI gene ID but for doing blast, there were the locus tags. so we need to use the conversion ncbi gene id to those locus tags so we have used the gene id symbol files
# gene id symbol files
gene_id_symbol files - /storage/madhu/chintamani/chintamanid/*_id_symbol.csv or symbols.csv (for falciparum it is having symbol others are with symbol)
# from here below the process is done for the 1kb 5mer 
# all homologs(ortholog) files 
path - /storage/madhu/chintamani/chintamanid/rbh_files/rbh_files_inner/species1_species2_rbh.csv for example file name likely to be'falciparum_knowlesi_rbh.csv'
here to note down one thing is that there for each of the gene symbol in the rbh files it is adding of .1 suppose for example if id in the locus tag is looking as PF3D7_0100300.1 then in gene id symbol file it will look like as PF3D7_0100300
# comparison files (these are comparison file of the species1 species 2 comparison and there respected correlations) also taking to note on it as it is having those correlations whose gene orthologs are exists
path - /storage/madhu/chintamani/chintamanid/network_compared/species1_species2_comparison.csv example - file name likely, 'falciparum_knowlesi_comparison.csv'
# counting of correlations files there 
here the below file of plasmodium knowlesi comparison is containing the count of those genes in the falciparum_knowlesi_comparison.csv where Corr_Species1 >= 0.5 and their ortholog_gene and Corr_species2 >=0.4 here the count of corr species 2 is done for only rows where first criteria of the corr_species2 is got satisfied. 
path here - /storage/madhu/chintamani/chintamanid/falci_knowlesi_conserved_counts.csv
# filtered file
here the below file of plasmodium knowlesi comparison is containing only those rows where Corr_Species1 >=0.5 and other content regarding the ortholog genes is not filtered.
path - /storage/madhu/chintamani/chintamanid/high_positive_correlation_falciparum_knowlesi.csv


