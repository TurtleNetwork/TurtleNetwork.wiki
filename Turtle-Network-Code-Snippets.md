## Php code snippets to show different types of TN balances online ##

Regular — that's how much TN you have, including those you leased;<br>
Available — the same as regular only without TN you leased / balance you can lease and spend;<br>
Effective — available plus those TN which is leased to you;<br>
Generating — the minimal effective for last 1000 blocks / balance gives you mining power;<br>


Regular;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["regular"], '.', -8, 0);`
`?>`

Available; <br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["available"], '.', -8, 0);`
`?>`

Effective; <br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/effectiveBalance/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["balance"], '.', -8, 0);`
`?>`

Generating;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["generating"], '.', -8, 0);`
`?>`

Show All Balances;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
					   `echo "Address:" ." ". $balans["address"] . "<br />\n";`
					   `echo "Regular Balance:" ." ". substr_replace($balans["regular"], '.', -8, 0) . "<br />\n";`
					   `echo "Generating Balance:" ." ". substr_replace($balans["generating"], '.', -8, 0) . "<br />\n";`
					   `echo "Available Balance:" ." ". substr_replace($balans["available"], '.', -8, 0) . "<br />\n";`
					   `echo "Effective Balance:" ." ". substr_replace($balans["effective"], '.', -8, 0) . "<br />\n";`
`?>`




## Cuplikan kode PHP untuk menunjukkan perbedaan jenis saldo online TN ##

Regular -- ---yaitu berapa banyak TN yg kamu miliki, termasuk yg di sewakan;<br>
Yg tersedia -- sama seperti reguler hanya tanpa yg di sewakan / saldo yg bisa anda sewa atau pakai;<br>
Efektif -- saldo tersedia di tambahe TN yg disewakan ke anda;<br>
Hasil -- minimal efektif untuk 1000 blok terakhir/ saldo yg memberi anda tenaga penambangan;<br>


Reguler;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["regular"], '.', -8, 0);`
`?>`

Tersedia; <br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["available"], '.', -8, 0);`
`?>`

Efektif; <br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/effectiveBalance/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["balance"], '.', -8, 0);`
`?>`

Menghasilkan;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
                       `echo substr_replace($balans["generating"], '.', -8, 0);`
`?>`

Semua saldo;<br>
`<?php`
`$url = "https://privatenode.blackturtle.eu/addresses/balance/details/ADDTurtleWalletADDRESS";`
                       `$response = file_get_contents($url);`
                       `$balans= json_decode($response, true);`
					   `echo "Address:" ." ". $balans["address"] . "<br />\n";`
					   `echo "Regular Balance:" ." ". substr_replace($balans["regular"], '.', -8, 0) . "<br />\n";`
					   `echo "Generating Balance:" ." ". substr_replace($balans["generating"], '.', -8, 0) . "<br />\n";`
					   `echo "Available Balance:" ." ". substr_replace($balans["available"], '.', -8, 0) . "<br />\n";`
					   `echo "Effective Balance:" ." ". substr_replace($balans["effective"], '.', -8, 0) . "<br />\n";`
`?>`