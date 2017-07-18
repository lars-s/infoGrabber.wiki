# # choose cards with MKM price between 0.5 and 5 that also have a value for goldfish price
SELECT * FROM `cards` WHERE (`price_avg_mkm` BETWEEN 0.5 AND 5) AND `price_avg_mtggoldfish` IS NOT null ORDER BY `cardname` ASC

# #experimental arbitrage
SELECT * FROM `cards` WHERE (`price_avg_mkm` BETWEEN 0.5 AND 5) AND `price_avg_mtggoldfish` AND (`price_avg_mkm`*3) < (`price_avg_mtggoldfish`/2)


# #arbitrage fodder
SELECT cardname, code, price_avg_mkm, price_avg_mtggoldfish, (price_avg_mtggoldfish/2) / (price_avg_mkm*3) as margin  FROM cards WHERE (price_avg_mkm BETWEEN 0.5 AND 5) AND price_avg_mtggoldfish AND (price_avg_mkm*3) < (price_avg_mtggoldfish/2) ORDER BY (price_avg_mtggoldfish/2) / (price_avg_mkm*3) DESC

# #arbitrade cash-out
SELECT cardname,code, price_avg_mkm, price_avg_mtggoldfish, (price_avg_mkm / price_avg_mtggoldfish) as margin  FROM cards WHERE (price_avg_mkm / price_avg_mtggoldfish >= 0.7) AND (price_avg_mkm BETWEEN 4 AND 40) AND (price_avg_mtggoldfish BETWEEN 3 AND 55) ORDER BY (price_avg_mkm / price_avg_mtggoldfish) DESC