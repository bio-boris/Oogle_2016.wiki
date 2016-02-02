ls
    ls
     find | grep *protein.fa.gz | xargs tar -xvf 
     find | grep *protein.fa > list_of_protein_databases 
     for db in \cat list_of_protein_databases`
     formatdb -p T -I db done`