# # choose cards with MKM price between 0.5 and 5 that also have a value for goldfish price
`SELECT * FROM `cards` WHERE (`price_avg_mkm` BETWEEN 0.5 AND 5) AND `price_avg_mtggoldfish` IS NOT null ORDER BY `cardname` ASC`

# #experimental arbitrage
`SELECT * FROM `cards` WHERE (`price_avg_mkm` BETWEEN 0.5 AND 5) AND `price_avg_mtggoldfish` AND (`price_avg_mkm`*3) < (`price_avg_mtggoldfish`/2)`


# #arbitrage and sort
`SELECT * FROM `cards` WHERE (`price_avg_mkm` BETWEEN 0.5 AND 5) AND `price_avg_mtggoldfish` AND (`price_avg_mkm`*3) < (`price_avg_mtggoldfish`/2) ORDER BY (`price_avg_mkm`*3) / (`price_avg_mtggoldfish`/2) DESC  `