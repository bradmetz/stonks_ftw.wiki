# Refactoring Stonks architecture as experiment for new project

## Goals
* decouple data collection/extraction, transformation, outputs, visualizations to be more modular and enable possible interactive flow development
* introduce stonks_flows to define ETL flows that can be automated or define "recipes" for analysis and processing to better enable experimentation and simulation
* keep utils for general utility functions
* uses the Pandas DataFrame as the base data structure for analytic workflows
* facilitate creation of new flows through interactive CLI

## Coding Guidelines
* keep return types consistent (dont return a DataFrame on success and int on failure ... its a pain to handle.  on error just return an empty DataFrame)
* use SUCCESS and FAILURE codes for output modules to indicate status since there is no return object

# Overview
The new stonks architecture is broken down into 5 core components with 1 support component which can be used to create analytic workflows, data processing pipelines, and visualizations.  The goal is to be able to easily add new capabilities to the core components so they are instantly available for use.  

### stonks_extract.py 
Contains all functions to pull data from source and output as DF. Examples include pulling all tickers, dividend history, and weekly reports from dividendhistory.org.  Also includes ability to read from local csv to enable local storage for analytics.  

### stonks_transform.py
Contains all functions to transform a dataframe to meet analytic goals.  Examples can be simple such as remove columns, add statistics but also more complex functions such as peak detection.  

### stonks_output.py
Contains all functions to output DF to various platforms.  Examples include output to csv, RDBMS, elasticsearch. 

### stonks_visualize.py
Contains all functions to create visualizations to be used in dashboards and visualizations.  Primarily based on plotly.

### stonks_flows.py
Contains predefined flows comprised of functions from the other modules to create predefined data pipelines and analytic workflows.  Can be used to define models for simulation or automated data flows like daily collectors.  Provides some examples of how to construct a workflow in stonks.  

### stonks_utils.py
Helper library containing general functions and global constants used across all modules.  