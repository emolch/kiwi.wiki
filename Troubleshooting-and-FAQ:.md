**Error:** After successful installation i try to run codes like kiwi tools or kiwi tools based codes and i get a error similar to:

'module not found'

**Solution:** You are using the master branch of pyrocko, for the kiwi tools to run you need the parengine branch. 

sudo git checkout origin/parengine             
sudo git pull                               
sudo python setup.py install


**Error:** Pyrocko is not compiling but i did follow the instructions. The error looks something like: 
       
  /usr/local/include/libmseed.h:628:6: error: unknown type name ‘off_t’  


**Solution:** 

in the file /usr/local/include/lmplatform.h in line 58 (in the '#if
defined(__linux__)... section), add a line

  #include <sys/types.h>
