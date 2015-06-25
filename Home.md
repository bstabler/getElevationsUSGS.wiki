get elevations for a list of x,y coordinates using the USGS national DEMS database

http://nationalmap.gov/epqs

"C:\Python26\python.exe" getElevations.py --nodes nodes.csv --nodes_out nodesZ.csv

Takes as input a CSV file with node id, x, y and returns id, x, y, z
