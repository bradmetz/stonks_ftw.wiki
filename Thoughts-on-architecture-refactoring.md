# Thoughts on architecture refactoring

## Overview
After playing around with my stonks data pipeline project for a bit, I can now see that with the future direction I want to go with my learning objectives, I will need to structure my code a little more logically to accommodate.  I want to apply a more defined collect : transform : output pipeline that will allow for more modular additions of future sources and outputs.  The transform layer will likely be the most complex so I will worry about the inputs and outputs first.  

This separation of input, transform, output will also allow for more modular additions.  It will also allow for better processing and analysis of data programatically.

## General model
The new proposed model will be very similar to a logstash pipeline in that modules will be broken down into collector, transforms, and outputs.  

### Collectors: 
Currently I have collector code for dividendhistory.org collection of tickers, dividend histories, and weekly reports.  I also have collectors for price history from yahoo using yfinance. 

### Transforms:
Although I do not really have any transforms right now, future transforms will include daily ratio calculations (notably dividend yield), buy/sell recommendations, pretty well any other analytic outputs.  

### Outputs:
Currently the default output is to write to flat csv in datasets directory structure.  Since my original intent was to backend the project into Elasticstack, I have logstash pipeline configs and an elasticsearch index structure defined.  Other outputs considered will be pandasdataframe for live analysis, redis, kafka, postgres.  