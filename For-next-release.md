README-ncbi-internal.txt
* line 129 shouldn't be there (cat test script with my own path)
* rework section around 129 so it's more clear
* Fix instructions in README-ncbi-internal.txt for updating taxonomy file 'mv' command should be 'cd'.
* Update rRNA_sensor (and create new release of rRNA_sensor) so that .pl scripts called from rRNA_sensor_script include the full path which means only to add a './' before them (and to verify that those scripts still work).
