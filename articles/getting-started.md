# Getting Started

## Examples

Here you’ll find a series of example of calls to
[`yf_get()`](https://docs.ropensci.org/yfR/reference/yf_get.md). Most
arguments are self-explanatory, but you can find more details at the
help files.

The steps of the algorithm are:

1.  check cache files for existing data
2.  if not in cache, fetch stock prices from YF and clean up the raw
    data
3.  write cache file if not available
4.  calculate all returns
5.  build diagnostics
6.  return the data to the user

### Fetching a single stock price

``` r

library(yfR)

# set options for algorithm
my_ticker <- 'GM'
first_date <- Sys.Date() - 30
last_date <- Sys.Date()

# fetch data
df_yf <- yf_get(tickers = my_ticker, 
                first_date = first_date,
                last_date = last_date)

# output is a tibble with data
head(df_yf)
```

    ## # A tibble: 6 × 11
    ##   ticker ref_date   price_open price_high price_low price_close   volume
    ##   <chr>  <date>          <dbl>      <dbl>     <dbl>       <dbl>    <dbl>
    ## 1 GM     2026-10-29       83.2       86.0      82.4        85.7  9623800
    ## 2 GM     2026-10-30       85.5       88.0      84.7        87.4 11693900
    ## 3 GM     2026-11-02       88.5       90.0      87.9        89.9  8431300
    ## 4 GM     2026-11-03       89.9       89.9      87.9        88.3  6436300
    ## 5 GM     2026-11-04       89.6       93.7      89.3        92.4  7607100
    ## 6 GM     2026-11-05       93.0       93.5      88.4        89.3 11315800
    ## # ℹ 4 more variables: price_adjusted <dbl>, ret_adjusted_prices <dbl>,
    ## #   ret_closing_prices <dbl>, cumret_adjusted_prices <dbl>

### Fetching many stock prices

``` r

library(yfR)
library(ggplot2)

my_ticker <- c('TSLA', 'GM', 'MMM')
first_date <- Sys.Date() - 100
last_date <- Sys.Date()

df_yf_multiple <- yf_get(tickers = my_ticker, 
                         first_date = first_date,
                         last_date = last_date)


p <- ggplot(df_yf_multiple, aes(x = ref_date, y = price_adjusted,
                                color = ticker)) + 
  geom_line()

p
```

![](getting-started_files/figure-html/unnamed-chunk-3-1.png)

### Fetching daily/weekly/monthly/yearly price data

``` r

library(yfR)
library(ggplot2)
library(dplyr)

my_ticker <- 'GE'
first_date <- '2005-01-01'
last_date <- Sys.Date()

df_dailly <- yf_get(tickers = my_ticker, 
                    first_date, last_date, 
                    freq_data = 'daily') %>%
  mutate(freq = 'daily')

df_weekly <- yf_get(tickers = my_ticker, 
                    first_date, last_date, 
                    freq_data = 'weekly') %>%
  mutate(freq = 'weekly')

df_monthly <- yf_get(tickers = my_ticker, 
                     first_date, last_date, 
                     freq_data = 'monthly') %>%
  mutate(freq = 'monthly')

df_yearly <- yf_get(tickers = my_ticker, 
                    first_date, last_date, 
                    freq_data = 'yearly') %>%
  mutate(freq = 'yearly')

# bind it all together for plotting
df_allfreq <- bind_rows(
  list(df_dailly, df_weekly, df_monthly, df_yearly)
) %>%
  mutate(freq = factor(freq, 
                       levels = c('daily', 
                                  'weekly',
                                  'monthly',
                                  'yearly'))) # make sure the order in plot is right

p <- ggplot(df_allfreq, aes(x = ref_date, y = price_adjusted)) + 
  geom_line() + 
  facet_grid(freq ~ ticker) + 
  theme_minimal() + 
  labs(x = '', y = 'Adjusted Prices')

print(p)
```

![](getting-started_files/figure-html/unnamed-chunk-4-1.png)

### Changing format to wide

``` r

library(yfR)
library(ggplot2)

my_ticker <- c('TSLA', 'GM', 'MMM')
first_date <- Sys.Date() - 100
last_date <- Sys.Date()

df_yf_multiple <- yf_get(tickers = my_ticker, 
                         first_date = first_date,
                         last_date = last_date)

print(df_yf_multiple)
```

    ## # A tibble: 210 × 11
    ##    ticker ref_date   price_open price_high price_low price_close  volume
    ##  * <chr>  <date>          <dbl>      <dbl>     <dbl>       <dbl>   <dbl>
    ##  1 GM     2026-08-20       84.2       86.4      83.7        86.2 4918500
    ##  2 GM     2026-08-21       85.8       88.4      85.8        87.9 5270500
    ##  3 GM     2026-08-24       87.9       88.3      85.7        87.0 4746600
    ##  4 GM     2026-08-25       87.0       87.1      85.6        85.8 4852000
    ##  5 GM     2026-08-26       86.0       86.6      84.9        86.3 5397500
    ##  6 GM     2026-08-27       85.9       87.1      85.9        86.2 7592500
    ##  7 GM     2026-08-28       87.6       88.3      85.6        86.3 7348400
    ##  8 GM     2026-08-31       86.3       87.2      86.0        86.3 8256300
    ##  9 GM     2026-09-01       86.3       87.2      85.2        85.6 5360000
    ## 10 GM     2026-09-02       85.6       86.6      83.9        84.9 5887800
    ## # ℹ 200 more rows
    ## # ℹ 4 more variables: price_adjusted <dbl>, ret_adjusted_prices <dbl>,
    ## #   ret_closing_prices <dbl>, cumret_adjusted_prices <dbl>

``` r

l_wide <- yf_convert_to_wide(df_yf_multiple)

names(l_wide)
```

    ## [1] "price_open"             "price_high"             "price_low"             
    ## [4] "price_close"            "volume"                 "price_adjusted"        
    ## [7] "ret_adjusted_prices"    "ret_closing_prices"     "cumret_adjusted_prices"

``` r

prices_wide <- l_wide$price_adjusted
head(prices_wide)
```

    ## # A tibble: 6 × 4
    ##   ref_date      GM   MMM  TSLA
    ##   <date>     <dbl> <dbl> <dbl>
    ## 1 2026-08-20  86.0  177.  345.
    ## 2 2026-08-21  87.7  177.  363.
    ## 3 2026-08-24  86.8  178.  349.
    ## 4 2026-08-25  85.6  179.  350.
    ## 5 2026-08-26  86.2  179.  346.
    ## 6 2026-08-27  86.0  178.  355.
