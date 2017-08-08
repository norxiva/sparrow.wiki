Here are the commands to run to add MariaDB to your system:

    sudo apt-get install software-properties-common
    sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xF1656F24C74CD1D8
    sudo add-apt-repository 'deb [arch=amd64] http://mirrors.tuna.tsinghua.edu.cn/mariadb/repo/10.2/debian stretch main'

Once the key is imported and the repository added you can install MariaDB with:

    sudo apt-get update
    sudo apt-get install mariadb-server


https://downloads.mariadb.org/mariadb/repositories/#mirror=tuna