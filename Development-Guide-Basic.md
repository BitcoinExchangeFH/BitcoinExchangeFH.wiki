The page is the fundamental development guide for developers. Before and after finishing developing your gateway, please have a look to plan and check whether the following points are considered.

### Gateway

1. To reduce number of records, please write the price depth into database only when the last price depth is different from the current price depth at the *TOP FIVE* levels.

```
            if instmt.get_l2_depth().is_diff(instmt.get_prev_l2_depth()):
                instmt.incr_order_book_id()
                self.insert_order_book(instmt)
```

2. Trade ID should be an unique identifier of a trade (although it is not a key in the database). In most cases exchange provides you the trade ID and you can just map the value directly. But in some special case the exchange does not (actually I never understand why such exchanges are counter intuitive). The simplest case is the trade ID is same as the row number. But in such case there is no way to recover.