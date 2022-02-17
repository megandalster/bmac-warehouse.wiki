BMAC-Warehouse is a web-based application that provides food inventory and delivery support
for BMAC, a food distribution non-profit in Walla Walla, Washington.

Installation: BMAC-Warehouse runs on an Apache/MySQL/PHP server with the PDO extension activated.  To install it, 

1. Download [BMAC Warehouse Demo](https://drive.google.com/drive/folders/1i-WvJtODn51Ff7OSvM3VjxvmyNDDg1fd?usp=sharing), which has 2 files: bmac-warehouse.zip and bmacwarehousedb.sql
1. create a MySQL database "bmacwarehousedb" on your server's localhost with user and password 
 = "bmacwarehousedb"
1. Import the file "bmacwarehousedb.sql" from your downloaded Demo Version into the 
database bmacwarehousedb.
1. Uncompress the file "bmac-warehouse.zip" and move it to the root directory of your server's localhost.
1. Point your browser to the file bmac-warehouse/index.php in the root directory.  You should see the BMAC Warehouse login screen.  
1. Login with Admin1234567890 (same password) to get full administrative access to BMAC-Warehouse on your server.

Usage: BMAC-Warehouse can run stand-alone on a LAMP server or it can be embedded inside an iframe
in a browser, which provides easy access for your users.  An example of such an embedding is
shown at https://npfi.org/homebase-demo/.

Credits: BMAC-Warehouse was developed at Whitman College in 2015 by Moustafa El Badry, Noah Jensen, Dylan Martin, Luis 
Munguia Orta, David Quennoz, and Allen Tucker.  Since then, it has been significantly upgraded by another 
Whitman College student team using a different development platform.

License: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)

For more details on using BMAC-Warehouse as a project in a CO-FOSS course, see our book
 (https://npfi.org/teaching-resources/).

For any questions, please contact [Allen Tucker](mailto:allen@npfi.org).
