* ribosensor.pl does not look in $RIBODIR dir for *ribotyper* modelinfo file when -i is used to specify *ribosensor* modelinfo file. Seems like it is ok if with ribosensor.pl -i <file>, <file> is in cwd, but not if it is in another dir.

* Ribolengthchecker does not look in directory the modelinfo file is in for the model file when -i is used, it only looks in $RIBODIR/model