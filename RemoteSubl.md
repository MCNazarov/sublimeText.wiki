#Installation# 

`curl -o /usr/local/bin/rmate https://raw.githubusercontent.com/aurora/rmate/master/rmate`
`sudo chmod +x /usr/local/bin/rmate`


# Usage# 
`ssh -R 52698:localhost:52698 user@example.com`

After running the server, you can just open the file by typing the following command in your remote system's terminal:
`rmate test.txt`

.. or if you renamed it to `rsubl` then ...

`rsubl test.txt`


