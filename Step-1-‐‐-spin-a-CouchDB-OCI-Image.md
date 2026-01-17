install podman

use docker.io/library/couchdb:latest image

volumnize /opt/couchdb/data folder with an empty folder

volumnize /opt/couchdb/etc/local.ini file with a text file reading <<EOF
[admins]
admin = password
EOF

YOU SHOULD CHANGE THE "admin=password" TO YOUR ADMIN USERNAME AND PASSWORD INITIALLY EVEN YOU WOULD CHANGE IT IN THE WEB INTERFACE

remember port 5984

remember /_utils path

