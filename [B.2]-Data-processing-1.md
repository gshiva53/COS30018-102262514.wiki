<h1><p align="center"> 
    Data Processing B.2
</h1>

**Name:** Shiva Gupta
**Student ID:** 102262514 
**Unit Code:** COS30018
**Task Number:** 2
**Repo link:** 

****
This report documents the process undertaken to process the data using desired parameters in a function. 

### Specifying the Dates for the Data set 

In the existing code base we have saved the dates and use them to load the data for training and testing, however we can do this in a load function and assign the existing values as default values so the code still runs as previous but it can be changed.

```C++
// Default values for the funtion 
TRAIN_START = dt.datetime(2012, 5, 23)     # Start date to read
TRAIN_END = dt.datetime(2020, 1, 7)       # End date to read

// Function definition 
def load_data(... , start_date = TRAIN_START, end_date = TRAIN_END); 

//function usages 
load_data() 
//function usage with dates
load_data(dt.datetime(2015, 8, 27), dt.datetime(2020, 8, 27))
```

1. The dates are then used to read the data from the `web.dataReader()` so we need to change it there. 

   ```C++
   data = web.DataReader(ticker, DATA_SOURCE, start_date, end_date)
   ```

2. 