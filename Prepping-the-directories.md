1. Unzip all files

```
cd /home/sadkhin2/scratch/phytozome_11
find | grep protein.fa.gz | xargs gunzip
```

2. Format the blast databases

```
find | grep protein.fa  | grep -v early_release > list_of_protein_databases
for db in `cat list_of_protein_databases`
do
        command="time formatdb -pT -i $db"
        echo $command
        $command
done
```

Step 3)
Create blast directories
*Optional - Split into smaller chunks for blast of 1000 or 100 sequences
*This will be required for > 3 top hits

Step 4)
Submit blast jobs
```

create lockfile
blastall -p -i Organism1.protein.fa -d Organism2.protein.fa -o Organism1.Organism2.blast.tmp -m8
mv Organism1.Organism2.blast.tmp  Organism1.Organism2.blast 
remove lockfile

qsub -q aces 'blast.qsub'
```

Step 5)
See which jobs failed, and resubmit as necessary


Step 6) 
Extract from blast the following columns
```
Query_ID,Subject_Rank,Subject_ID,Subject_TopHit,Query_Expect,Query_PID,Query_BS,Subject_Expect,Subject_PID,Subject_BS
Athaliana_100,1,Zmays_101,Athaliana_100,1e-99,100,123,Athaliana_1,1e-99,100,123
Athaliana_100,2,Zmays_102,Athaliana_100,1e-99,100,123,Athaliana_1,1e-99,100,123
Athaliana_100,1,Zmays_103,Athaliana_101,1e5,100,123,Athaliana_1,1e-20,100,123
```

