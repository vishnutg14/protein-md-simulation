# Analysis of 4FL2 (SYK) protein

## Cleaning pdb
1. Removed all HETATM, including water and named it 4fl2_clean.pdb
```
pdb4amber -i 4fl2_clean.pdb -o 4fl2_processed.pdb --reduce --dry -a
```

## Generating Topology and Coordinate Files
1. Generated topology and coordinate files using **tleap**
2. Named it apo.prmtop and apo.inpcrd, respectively and stored it in a new folder in 4fl2_trial/amber_processed/leap

# Minimization
```
$AMBERHOME/bin/sander -O -i min/min.in -o min/min.out -p leap/apo.prmtop -c leap/apo.inpcrd -r min/min.ncrst -inf min/min.mdinfo
```
Created a new folder named 'min' in `amber_processed/`

Input file is placed in the `amber_processed/heat`


# Heating
```
$AMBERHOME/bin/sander -O -i heat/heat.in -o heat/heat.out -p leap/apo.prmtop -c min/min.ncrst -r heat/heat.ncrst -x heat/heat.nc -inf heat/heat.mdinfo
```
Did the same for heating and created a new folder named 'heat' in `amber_processed/`

Input file is placed in the `amber_processed/heat`

# Production
```
$AMBERHOME/bin/sander -O -i product/prod.in -o product/prod.out -p leap/apo.prmtop -c heat/heat.ncrst -r product/prod.ncrst -x product/prod.nc -inf product/prod.info &
```
created a new folder named product in `amber_processed/`

Input files in `product` folder

> Note: Removed trajectory files since they were taking over 2GB of space!
