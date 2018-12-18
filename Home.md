Welcome to the gpdb_chart wiki!

Basic Usage: 
* py_basic_plot_chart 
<br/>

```sql
SELECT home_project.py_basic_plot_chart(X, Y, 'Stock Price', legend, NULL, opt)
FROM (
SELECT string_agg(s_close::text, ',' order by s_date) Y,
	string_agg((s_date - '2017-01-01'::date)::text, ',' order by s_date) X,
	string_agg(code, ',' order by s_date) legend,
	'{
    "style":"bmh", 
    "fig": {"x_size": 12, "y_size": 6}, 
    "legend":{"loc":"upper right"},
    "axes":{"format":"o-","alpha":0.7, "markerisze":5, "linewidth":2}, 
    "color":{"map":"viridis"}
    }' opt
FROM stock.price
WHERE code = '090435.KS'
) as a
```


* py_ma_band_plot_chart 
<br/>

```sql
SELECT home_project.py_ma_band_plot_chart(X, Y, title, 20, 2.0, opt)
FROM (
SELECT string_agg(s_close::text, ',' order by s_date) Y,
	string_agg((s_date - '2017-01-01'::date)::text, ',' order by s_date) X,
	code title,
	'{
    "style":"bmh", 
    "fig": {"x_size": 12, "y_size": 6}, 
    "legend":{"loc":"upper right"},
    "axes":{"format":"-","alpha":0.7, "markerisze":5, "linewidth":2}, 
    "color":{"pallete":["#173F5F", "#ED553B"]},
    "band":{"fill_color":"#F6D55C", "fill_alpha":0.5}
    }' opt
SELECT *
FROM stock.price
WHERE code IN ('000240.KS', '090435.KS')
GROUP BY code
) as a
```