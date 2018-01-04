# 4th Jan 2018

So far the working scope example is sampling 9205 input A0 in scan mode.   The basic VI then takes the output value directly to a simple indicator.   The type of the indicator by default is SGL (single precision float).  I'd now like to hook this up to an X-Y graph object, but the input terminal of the X-Y graph requires a DBL (double precision).  Struggling to find a way to route and convert the data type, so back to Google.
