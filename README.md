[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/e_s827HM)
| Name           | NRP        | Kelas     |
| ---            | ---        | ----------|
| Akhamar Elnath Chaniago | 5025231281 | B |



## Put your topology config image here!

<img width="895" height="688" alt="image" src="https://github.com/user-attachments/assets/c7a80ee2-9ade-462f-b4d6-dd618beadd74" />


## Put your GNS3 Project file here!

https://drive.google.com/file/d/1uBne4X4fd-a-efnvEOplWbX8wRjKCn1L/view?usp=sharing

<br>

## Soal 1

> Setup Topo

> _Document the results of the subnet grouping that has been created._

**Answer:**

- Screenshot

<img width="895" height="688" alt="Screenshot 2025-12-26 163554" src="https://github.com/user-attachments/assets/58592d2a-cfea-4ebf-9c01-8082b0aa2023" />


- Explanation

  The network configuration was setup as a static configuration accordingly to the requirements of the problem. I am making slight alterations here from the original setup which is a router based on netics-pc with an added network adapter, and a NAT node. Here are the network configurations.

  * Aline
    ```
    auto eth0
    iface eth0 inet dhcp
        post-up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
        post-up echo 1 > /proc/sys/net/ipv4/ip_forward

    auto eth1
    iface eth1 inet static
        address 10.86.2.1
        netmask 255.255.255.0

    auto eth2
    iface eth2 inet static
        address 10.86.3.1
        netmask 255.255.255.0

    auto eth3
    iface eth3 inet static
        address 10.86.4.1
        netmask 255.255.255.0

    auto eth4
    iface eth4 inet static
        address 10.86.5.1
        netmask 255.255.255.0

    ```
  * Lune
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.2.2
        netmask 255.255.255.0
        gateway 10.86.2.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Sciel
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.2.3
        netmask 255.255.255.0
        gateway 10.86.2.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Gustave
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.2.4
        netmask 255.255.255.0
        gateway 10.86.2.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Renoir
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.3.2
        netmask 255.255.255.0
        gateway 10.86.3.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Verso
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.3.3
        netmask 255.255.255.0
        gateway 10.86.3.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Alicia
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.4.2
        netmask 255.255.255.0
        gateway 10.86.4.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Maelle
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.5.2
        netmask 255.255.255.0
        gateway 10.86.5.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Monocco
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.5.3
        netmask 255.255.255.0
        gateway 10.86.5.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```
  * Esquie
    ```
    auto eth0
    iface eth0 inet static
        address 10.86.5.4
        netmask 255.255.255.0
        gateway 10.86.5.1
        up echo nameserver 10.86.3.2 > /etc/resolv.conf
        up echo nameserver 10.86.3.3 >> /etc/resolv.conf
    ```

<br>

## Soal 2

> Buatlah konfigurasi untuk domain 
> **lune33.com** → ke IP node Lune , 
> **sciel33.com** → ke IP node Sciel ,
> **gustave33.com** → ke IP node Gustave 
> pada DNS Master Renoir. Kemudian konfigurasikan node Verso sebagai DNS Slave yang bekerja untuk DNS Master Renoir.

> _Dns Configuration , on  the DNS Master (Renoir)_
> _lune33.com → IP of node Lune ,_
> _sciel33.com → IP of node Sciel ,_
> _gustave33.com → IP of node Gustave_
> _Configure Verso as the DNS Slave that works with DNS Master Renoir._

**Answer:**

- Screenshot

- Explanation

  For this task, you are supposed to configure certain zones to allocate towards webserver IPs. We first configure **Renoir** by changing the options file.  
  `/etc/bind/named.conf.options`
  ```
  options {
      directory "/var/cache/bind";
      
      allow-query { 10.86.2.0/24; 10.86.3.0/24; 10.86.4.0/24; 10.86.5.0/24; };

      allow-transfer{ 10.86.3.3; };

      allow-recursion { 10.86.2.0/24; 10.86.3.0/24; 10.86.4.0/24; 10.86.5.0/24; };
      recursion yes;
      
      forwarders {
          8.8.8.8;
          8.8.4.4;
      };

      listen-on-v6 { any; };
  };
  ```
  After which, we configure the local file to define each zone. Notice how each zone has an `allow-transfer` line, which defines that it may be transferred to the slave located at `10.86.3.3`.  
  `/etc/bind/named.conf.local`
  ```
  zone "lune33.com" {
      type master;
      file "/etc/bind/zones/db.lune33.com";
      allow-transfer { 10.86.3.3; };
  };

  zone "sciel33.com" {
      type master;
      file "/etc/bind/zones/db.sciel33.com";
      allow-transfer { 10.86.3.3; };
  };

  zone "gustave33.com" {
      type master;
      file "/etc/bind/zones/db.gustave33.com";
      allow-transfer { 10.86.3.3; };
  };
  ```

  After which, configure the zones. we'll gather them up within this folder:
  ```
  mkdir /etc/bind/zones
  ```

  * `/etc/bind/zones/db.lune33.com`
    ```
    $TTL    604800
    @       IN      SOA     ns1.lune33.com. root.lune33.com. (
                                1         ; Serial
                           604800         ; Refresh
                            86400         ; Retry
                          2419200         ; Expire
                           604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns1.lune33.com.
    @       IN      NS      ns2.lune33.com.
    ns1     IN      A       10.86.3.2       ; Renoir's IP
    ns2     IN      A       10.86.3.3       ; Verso's IP
    @       IN      A       10.86.2.2       ; Lune's IP
    ```
  * `/etc/bind/zones/db.sciel33.com`
    ```
    $TTL    604800
    @       IN      SOA     ns1.sciel33.com. root.sciel33.com. (
                                1         ; Serial
                           604800         ; Refresh
                            86400         ; Retry
                          2419200         ; Expire
                           604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns1.sciel33.com.
    @       IN      NS      ns2.sciel33.com.
    ns1     IN      A       10.86.3.2     ; Renoir's IP
    ns2     IN      A       10.86.3.3     ; Verso's IP
    @       IN      A       10.86.2.3     ; Sciel's IP
    ```
  * `/etc/bind/zones/db.gustave33.com`
    ```
    $TTL    604800
    @       IN      SOA     ns1.gustave33.com. root.gustave33.com. (
                                1         ; Serial
                           604800         ; Refresh
                            86400         ; Retry
                          2419200         ; Expire
                           604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns1.gustave33.com.
    @       IN      NS      ns2.gustave33.com.
    ns1     IN      A       10.86.3.2     ; Renoir's IP
    ns2     IN      A       10.86.3.3     ; Verso's IP
    @       IN      A       10.86.2.4     ; Gustave's IP
    ```
 
 After you're done, do a quick run with `service named restart` and continue to configuring **Verso**, starting out from the options file (exact same as Renoir).
 `/etc/bind/named.conf.options`
  ```
  options {
      directory "/var/cache/bind";
      
      allow-query { 10.86.2.0/24; 10.86.3.0/24; 10.86.4.0/24; 10.86.5.0/24; };

      allow-recursion { 10.86.2.0/24; 10.86.3.0/24; 10.86.4.0/24; 10.86.5.0/24; };
      recursion yes;
      
      forwarders {
          8.8.8.8;
          8.8.4.4;
      };

      listen-on-v6 { any; };
  };
  ```
  After which, we can finally define the local file. make sure you change the type to slave and the 'allow-transfer' block into 'masters'.  
  `/etc/bind/named.conf.local`
  ```
  zone "lune33.com" {
      type slave;
      file "/var/lib/bind/db.lune33.com";
      masters { 10.86.3.2; };
  };

  zone "sciel33.com" {
      type slave;
      file "/var/lib/bind/db.sciel33.com";
      masters { 10.86.3.2; };
  };

  zone "gustave33.com" {
      type slave;
      file "/var/lib/bind/db.gustave33.com";
      masters { 10.86.3.2; };
  };
  ```
  Same as on Renoir, restart the dns once done with `service named restart`.

<br>

## Soal 3

> Tambahkan subdomain alias berupa exp.lune33.com yang mengarah ke alamat lune33.com dan exp.sciel33.com yang mengarah ke alamat sciel33.com (HINT: CNAME). Selain itu, tambahkan konfigurasi untuk melakukan reverse DNS lookup untuk domain gustave33.com

> _Subdomain Configuration,_ 
> _Add alias subdomains (HINT: CNAME)._
> _exp.lune33.com → alias to lune33.com_
> _exp.sciel33.com → alias to sciel33.com_
> _Also, configure reverse DNS lookup for the domain gustave33.com._

**Answer:**

- Screenshot

  ![pic](/images/3.png)

- Explanation

  In order to complete this task, we need to add a subdomain to each of the required servers, which in this case is Lune and Sciel. We can do that by adding this line to each zone configuration file (`/etc/bind/zones/db.lune33.com` and `/etc/bind/zones/db.sciel33.com`). Quick note that this is done within **Renoir**.
  ```
  exp    IN      CNAME      @
  ```
  Afterwards, we can continue with adding a reverse DNS lookup for Gustave by changing a few things. The first is the local file, we add a reverse zone as follows.  
  `/etc/bind/named.conf.local`
  ```
  zone "2.81.10.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.10.86.2";
    allow-transfer { 10.86.3.3; };
  };
  ```
  We allocate Renoir as the master and Verso as the slave. After which, we create the zone configuration file on `/etc/bind/zones/db.10.86.2`

  ```
  $TTL    604800
  @       IN      SOA     ns1.gustave33.com. root.gustave33.com. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
  ;
  @       IN      NS      ns1.gustave33.com.
  @       IN      NS      ns2.gustave33.com.
  4       IN      PTR     gustave33.com.
  ```

  After thats done, we can move on to configuring things in **Verso**. Start by adding the new block to Verso's local file aswell. This time, as a slave.
  `/etc/bind/named.conf.local`

  ```
  zone "2.81.10.in-addr.arpa" {
    type slave;
    file "/var/lib/bind/db.10.86.2";
    masters { 10.86.3.2; };
  };
  ```

  After all modifications done, run `service named restart` on all DNS Servers to make sure it updates accordingly. Make sure to iterate the serial after every update and synchronize it across all DNS servers as a best practice.

<br>

## Soal 4

> Buatlah subdomain berupa expedition.gustave33.com dan delegasikan subdomain tersebut dari Renoir ke Verso dengan alamat IP tujuan adalah node Gustave. Kemudian, matikan Renoir dan coba lakukan ping ke semua domain dan subdomain yang telah dikonfigurasikan pada nomor 2, 3, dan 4.

> _Create a subdomain expedition.gustave33.com and delegate it from Renoir to Verso, with the target IP being node Gustave.Then, turn off Renoir and try pinging all domains and subdomains configured in tasks 2, 3, and 4 to verify delegation works correctly._

**Answer:**

- Screenshot

  ![pic](/images/4.png)

- Explanation

  For this problem, we will *attempt* solving this. In theory, we need to implement a few things to both DNS servers. We start off with Renoir and add a few lines into gustave's zone configuration file in `/etc/bind/zones/db.gustave33.com`
  ```
  $TTL    604800
  @       IN      SOA     ns1.gustave33.com. root.gustave33.com. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
  ;
  @       IN      NS      ns1.gustave33.com.
  @       IN      NS      ns2.gustave33.com.
  ns1     IN      A       10.86.3.2     ; Renoir's IP
  ns2     IN      A       10.86.3.3     ; Verso's IP
  @       IN      A       10.86.2.4     ; Gustave's IP
  expedition      IN      NS      ns.expedition.gustave33.com.
  ns.expedition.gustave33.com.    IN  A   10.86.3.3
  ```

  After which, we restart `named` and continue with Verso. Define the additional subdomain within the `/etc/bind/named.conf.local` file but as a master instead of a slave.
  ```
  zone "expedition.gustave33.com" {
      type master;
      file "/etc/bind/zones/db.expedition.gustave33.com";
  };
  ```

  After which, define the new subdomain's zone configuration file within `/etc/bind/zones/db.expedition.gustave33.com`.
  ```
  $TTL    604800
  @       IN      SOA     ns.expedition.gustave33.com. root.expedition.gustave33.com. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
  ; 
  @       IN      NS      ns.expedition.gustave33.com.
  ns      IN      A       10.162.3.3    ; IP Verso
  @       IN      A       10.162.2.4    ; IP Gustave
  ```

  Once done, we can restart the dns using `service named restart`

<br>

## Soal 5

> Konfigurasi node Lune, Sciel, dan Gustave agar berfungsi sebagai web server Nginx yang akan menyajikan halaman profil, dimana halaman profil akan berbeda untuk setiap node. Dari folder berikut, gunakan profile_lune.html untuk menyajikan halaman profil di node Lune, profile_sciel.html untuk menyajikan halaman profil di node Sciel, dan profile_gustave.html untuk menyajikan halaman profil di node Gustave. Konfigurasikan Nginx di setiap node untuk menyimpan custom access log ke file /tmp/access.log dan error log ke file /tmp/error.log. 

> _Configure Lune, Sciel, and Gustave as Nginx web servers serving profile pages, where each node has a unique profile page:_
> _- Use profile_lune.html for Lune_
> _- Use profile_sciel.html for Sciel_
> _- Use profile_gustave.html for Gustave_
> _In each web server, Configure Nginx to store custom logs:_
> _- Access log: /tmp/access.log_
> _- Error log: /tmp/error.log_

**Answer:**

- Screenshot

  Observe the `<title>` on each screenshot.
  - Lune ![pic](/images/5_lune.png)
  - Sciel ![pic](/images/5_sciel.png)
  - Gustave ![pic](/images/5_gustave.png)

- Explanation

  Deploying websites onto the three web servers can be done using nginx. We can start off by downloading nginx on each web server. The steps are exactly the same, the only difference here is only the page we are going to deploy.
  ```
  apt update && apt install nginx -y
  service nginx start
  ```
  Afterwards, we can download the html files provided in this [drive link](). I first retrieve the download link for each file (Note: The download link displayed on google drive's website and the actual download link is different, so make sure you get the direct download link. Additional note: the download link has a timeout and will cease to work after a certain amount of time).
  ```md
  curl -o /var/www/html/index.nginx-debian.html <url>
  ``` 
  Im directing my downloads directly within where nginx looks for html files to display. Afterwards, run `service nginx restart` to make sure everything runs well.

<br>

## Soal 6

> Setelah website berhasil dideploy pada masing-masing node web server dan halaman dapat menampilkan profil yang sesuai,  buatlah custom access log ke file /tmp/access.log di masing-masing node web server menggunakan format log tertentu seperti di bawah:
> - Tanggal dan waktu akses dalam format standar log.
> - Nama node yang sedang diakses.
> - Alamat IP klien yang mengakses website.
> - Metode HTTP dan URI yang diakses oleh klien.
> - Status respons HTTP yang diberikan oleh server.
> - Jumlah byte yang dikirimkan dalam respons.
> - Waktu yang dihabiskan oleh server untuk menangani permintaan.
> - Contoh format log yang sesuai:
>   [01/Oct/2024:11:30:45 +0000] Jarkom Node Lune Access from 192.168.1.15 using method "GET /resep/bayam HTTP/1.1" returned status 200 with 2567 bytes sent in 0.038 seconds

> _After successfully deploying each website and verifying the correct profile page is displayed, create a custom access log in /tmp/access.log on each web server using the following format:_
> _- Date and time of access (standard log format)_
> _- Name of the node being accessed_
> _- IP address of the client accessing the website_
> _- HTTP method and URI accessed by the client_
> _- HTTP response status code_
> _- Number of bytes sent in the response_
> _- Time taken by the server to process the request_
> _- Example Log Format:_
> _[01/Oct/2024:11:30:45 +0000] Jarkom Node Lune Access from 192.168.1.15 using method "GET /resep/bayam HTTP/1.1" returned status 200 with 2567 bytes sent in 0.038 seconds_

**Answer:**

- Screenshot

  ![pic](/images/6.png)

- Explanation

  We need to define two types of custom logs. For that, we need to define the log path within `/etc/nginx/sites-available/default` for each web server.
  ```
  ...
  access_log /tmp/access.log jarkom_custom;
  error_log /tmp/error.log;
  ...
  ```

  Afterwhich, we need to define the `jarkom_custom` variable's custom log format within `/etc/nginx/nginx.conf`
  ```md
  log_format jarkom_custom '[$time_local] Jarkom Node <server_name> Access from $remote_addr using method "$request" returned status $status with $body_bytes_sent bytes sent in $request_time seconds';
  ```

  As per usual, we need to restart the nginx after any modifications done using `service nginx restart`

<br>

## Soal 7

> Gustave merupakan web server yang tidak disarankan untuk dilihat oleh publik. Maka dari itu, ubahlah konfigurasi nginx sehingga halaman profil Gustave menjadi hanya bisa di akses melalui port 8080 dan 8888.

> _The Gustave web server should not be publicly accessible.
Modify the Nginx configuration so that Gustave’s profile page can only be accessed through ports 8080 and 8888._

**Answer:**

- Screenshot

  * Port 8080 ![pic](/images/7_8080.png)
  * Port 8888 ![pic](/images/7_8888.png)

- Explanation

  We are going to limit the access towards Gustave's website. To do this, we need to make changes towards their `/etc/nginx/sites-available/default` file. Comment out the initial listen port and add our own ones.
  ```sh
  # listen 80 default_server;
  # listen [::]:80 default_server;
  listen 8080;
  listen 8888;
  ```

  As per usual, we need to restart the nginx after any modifications done using `service nginx restart`


<br>

## Soal 8

> Untuk mempermudah program ekspedisi, maka node Lune, Sciel, Gustave sepakat untuk membuat halaman informasi dengan konten yang sama. Maka dari itu, buatlah lagi 1 server block di dalam konfigurasi nginx yang akan menyajikan file HTML ini. Namun, mereka ingin menyajikan halaman informasi tersebut di port yang berbeda-beda, yaitu Lune menggunakan port 8000, Sciel menggunakan port 8100, dan Gustave menggunakan port 8200.

> _To simplify coordination for the expedition program, Lune, Sciel, and Gustave agree to create a shared information page with the same content. Add one more server block in each node’s Nginx configuration that serves this HTML file 
Each node should serve the information page on a different port:_
> _- Lune → port 8000_
> _- Sciel → port 8100_
> _- Gustave → port 8200_

**Answer:**

- Screenshot

  * Lune ![pic](/images/8_lune.png)
  * Sciel ![pic](/images/8_sciel.png)
  * Gustave ![pic](/images/8_gustave.png)

- Explanation

  In order to achieve this, we will first download the info.html file for each webserver. The same method is used as for [Task 5](#soal-5).
  ```
  curl -o /var/www/html/info.html <url>
  ```

  After downloading that, we can start by adding another server block below the existing one on each server within the `/etc/nginx/sites-available/default` file. We do this by specifying port `8000` for Lune, `8100` for Sciel, and `8200` for Gustave.
  ```
  server {
    listen <port based on each server>;

    root /var/www/html;
    index info.html;

    location / {
        try_files /info.html =404;
    }
  }
  ```
  After any modifications, please run `service nginx restart`

<br>

## Soal 9

> Untuk mempermudah akses ke profil tiap anggota ekspedisi, buatlah 1 domain lagi yaitu "expeditioners.com" yang akan mengarah ke Alicia. Lalu, untuk mencegah overload dari salah satu web server, konfigurasikan reverse proxy Alicia agar bisa forward request ke server yang sesuai berdasarkan URL profile yang diminta oleh klien dengan ketentuan sebagai berikut:
> -  Request untuk “expeditioners.com/profil_lune” harus dialihkan ke halaman profil web server Lune.
> -  Request untuk “expeditioners.com/profil_sciel” harus dialihkan ke halaman profil web server Sciel.
> -  Request untuk “expeditioners.com/profil_gustave” harus dialihkan ke halaman profil web server Gustave.
> Jika terdapat request ke URL selain profil yang ditentukan, reverse proxy akan mengalihkan ke halaman informasi pada web server Lune.

> _To make it easier to access each member’s profile, create a new domain “expeditioners.com” that points to Alicia. "
Configure Alicia’s reverse proxy (Nginx) to forward requests to the correct web server based on the requested URL, with the following rules:_
> _- Request URL expeditioners.com/profil_lune, Forward To Lune’s profile page_
> _- Request URL expeditioners.com/profil_sciel, Forward To Sciel’s profile page_
> _- Request URL expeditioners.com/profil_gustave, Forward To Gustave’s profile page_
> _- Any other URL, Forward To Lune’s information page_

**Answer:**

- Screenshot

  * Lune ![pic](/images/9_lune.png)
  * Sciel ![pic](/images/9_sciel.png)
  * Gustave ![pic](/images/9_gustave.png)
  * Landing ![pic](/images/9_landing.png)
  * Random Directory ![pic](/images/9_notfound.png)

- Explanation

  We are going to repeat configuring nginx but within Alicia. We start by configuring the dns for a new "expeditioners.com" within the `etc/bind/named.conf.local` file.
  ```
  ...
  zone "expeditioners.com" {
    type master;
    file "/etc/bind/zones/db.expeditioners.com";
    allow-transfer { 10.86.3.3; };
  };
  ...
  ```

  After that, we define the zone configuration file within `/etc/bind/zones/etc/bind/zones/db.expeditioners.com`.
  ```
  $TTL    604800
  @       IN      SOA     ns1.expeditioners.com. root.expeditioners.com. (
                              1         ; Serial 
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
  ;
  @       IN      NS      ns1.expeditioners.com.
  @       IN      NS      ns2.expeditioners.com.
  ns1     IN      A       10.86.3.2     ; Renoir's IP
  ns2     IN      A       10.86.3.3     ; Verso's IP
  @       IN      A       10.86.4.2     ; Alicia's IP
  ```

  We do the same with Verso's local file to make sure it recognizes it  
  `/etc/bind/named.conf.local`
  ```
  zone "expeditioners.com" {
      type slave;
      file "/var/lib/bind/db.expeditioners.com";
      masters { 10.86.3.2; };
  };
  ```

  Don't forget to run `service named restart` on both DNS servers.

  We can now start configuring nginx in Alicia. Start off by installing nginx.
  ```
  apt update && apt install nginx -y
  service nginx start
  ```

  After that is done, we can create a reverse proxy setup to redirect traffic onto the web servers. this is done by modyfing the `/etc/nginx/sites-available/default` file.
  ```
  server {
      listen 80;
      server_name expeditioners.com;

      location /profil_lune {
          proxy_pass http://10.86.2.2/;
      }

      location /profil_sciel {
          proxy_pass http://10.86.2.3/;
      }

      location /profil_gustave {
          proxy_pass http://10.86.2.4:8080/;
      }

      location / {
          proxy_pass http://10.86.2.2:8000/;
      }
  }
  ```

  We abide with the four requirements that this problem indicated which was for paths directed to:
  - `/profil_lune` to the Lune web server
  - `/profil_sciel` to the Sciel web server
  - `/profil_gustave` to the Gustave web server
  - And for any other directories (including empty string or only `expeditioners.com`) to redirect to the info.html file located within Lune.

  After any modifications, please run `service nginx restart` to load your changes.

<br>

## Soal 10

> Untuk mendistribusikan traffic halaman informasi, atur Reverse Proxy Alicia agar dapat membagi pekerjaan kepada web server Lune, Sciel, dan Gustave secara optimal menggunakan algoritma Round-robin. Pastikan target pembagian load merupakan halaman informasi, bukan halaman profil masing-masing web server.

> _To distribute traffic for the information page, configure the reverse proxy (Alicia) to use Round-robin load balancing between the three web servers: Lune, Sciel, and Gustave.
Ensure that only the information page is included in the load-balancing configuration - not the profile pages._

**Answer:**

- Screenshot

  ![pic](/images/10.png)

- Explanation

  Load balancing when accessing info.html here can be done by adding a list of servers or IPs to access whenever a certain requirement or path is accessed. For this, we direct them to a variable called `info_page_servers` as seen on the code below. 

  ```
  upstream info_page_servers {
      server 10.86.2.2:8000;
      server 10.86.2.3:8100;
      server 10.86.2.4:8200;
  }

  server {
      listen 80;
      server_name expeditioners.com;

      location /profil_lune {
          proxy_pass http://10.86.2.2/;
      }

      location /profil_sciel {
          proxy_pass http://10.86.2.3/;
      }

      location /profil_gustave {
          proxy_pass http://10.86.2.4:8080/;
      }

      location / {
          proxy_pass http://info_page_servers/;
      }
  }
  ```

  By default, load balancing with nginx utilizes round robin so we do not need to add any other lines. Finally, restart the nginx using `service nginx restart` to finish your changes.

<br>
  
## Problems

## Revisions (if any)
