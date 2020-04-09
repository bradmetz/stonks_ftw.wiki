# Schema breakdown for all record formats
Overall it is necessary to use the ticker + exchange as a primary key (or pseudo-primary key) to access data by symbol.  This is to account for stocks that are listed on both the Canadian and American exchanges. 

### Dividend History Tickers (from dividendhistory.org)
This is the seed list of tickers used to populate all other data sets.  

* default flat file location: <project_dir>/datasets/DH_tickers*.csv
* elasticsearch default index: stonks_tickers
* logstash pipeline (from csv above): manual_logstash_load_tickers.config

```
DH_ticker {
   symbol : string                     # stock ticker symbol (no exchange)
   company : string                    # company name
   yield_snap : float                  # dividend yield (%) at day of download 
   ex_div_date_snap : string(date)     # next ex-div at day of download
   exchange : string                   # exchange the ticker is one of TSX, NYSE, NASDAQ
   ex_div_date_snap_epoch : timestamp  # epoch timestamp representation of ex-div date snapshot 
}
```
### Dividend History Per Stock Dividend payout history
Dividend payout history by symbol from dividendhistory.org.  This site accounts for splits in dividend payouts to payout amounts are adjusted retroactively for splits. 

* default flat file location: <project_dir>/datasets/<exchange>/DH_div_history*.csv
* elasticsearch default index: stonks_div_history
* logstash pipeline (from csv above): manual_logstash_load_div_history.config

```
DH_div_history{
   symbol : string                  # ticker symbol   
   exchange : string                # one of TSX, NYSE, NASDAQ
   ex_div_date : string             # declared ex-dividend date for payment
   payout_date : string             # payout date for this payment
   cash_amount : float              # split adjusted cash payout amount
   ex_div_date_epoch : timestamp    # epoch representation of ex-div date
   payout_date_epoch : timestamp    # epoch representation of payout date
}
```
### Dividend History Weekly Summary reports
Reports generated on dividendhistory.org every Friday containing tons of financial data.  

* default flat file location: <project_dir>/datasets/weekly_divhistory_reports/{CAN|USA}/div_history_report*.csv
* elasticsearch default index: stonks_weekly_reports
* logstash pipeline (from csv above): manual_logstash_load_DH_weekly.config

```
DH_weekly_report{
   symbol : string                   # ticker symbol
   market_country : string           # reports are broken down by country (not exchange). either CAN or USA
   company : string                  # company name
   price_snap : float                # price snapshot on day of report
   yield_snap : float                # dividend yield snapshot on day of report 
   ex_div_date_snap : string         # next ex-div date from date of report          
   pay_ratio : float                 # dividend payout ratio on report date
   PE : float                        # price to earnings on report date
   PB : float                        # price to book ratio on report date
   beta : float                      # beta on day of report
   mkt_cap : integer                 # market cap on report day
   week_change : float               # change in price from last week (%)
   month_change : float              # change in price from 1 month ago (%)
   2_month_change : float            # change in price from 2 months ago (%)
   3_month_change : float            # change in price from 3 months ago (%)
   6_month_change : float            # change in price from 6 months ago (%)
   1_year_change : float             # change in price from last year (%)
   report_date_epoch : timestamp     # epoch rep of the date of this report
   div_freq : string                 # dividend payout frequency (single letter rep (S, A, M, Q, U)
   ex_div_epoch : timestamp          # epoch rep of next ex-div date from report date
}
```
### Daily price history yahoo finance (using yfinance)
Full price history by day for each ticker provided (DH list by default).  This data set by default grabs entire price history by day.  This dataset is quite large and takes a few minutes to download due to volume. 

* default flat file location: <project_dir>/datasets/price_history/yahoo_price_history*.csv
* elasticsearch default index: stonks_price_history
* logstash pipeline (from csv above): manual_logstash_load_price_history.config

```
daily_price_history{
   symbol : string                 # ticker symbol
   exchange : string               # exchange (one of TSX, NYSE, NASDAQ)
   price_date : string             # date of price record
   open : float                    # opening price on date price_date
   high : float                    # high price on date price_date
   low : float                     # low price on date price_date
   close : float                   # closing price on date price_date
   volume : integer                # trading volume on date price_date
   dividend : float                # amount paid out that day 
   splits : float                  # split ratio for split on price_date
   price_date_epoch : timestamp    # epoch rep of price_date
}
```

