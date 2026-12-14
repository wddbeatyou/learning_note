## openssh 源码编译

### 1.下载源码

```
网址：https://mirrors.aliyun.com/pub/OpenBSD/OpenSSH/portable/
安装包：openssh-10.6p1.tar.gz
```

### 2.安装依赖

```
# 下载离线包
sudo apt-get update
sudo apt-get download $(apt-rdepends build-essential zlib1g-dev libssl-dev libpam0g-dev | grep -v "^ " | grep -vE "^(debconf-2\.0|libc-dev)$" | sort -u)
sudo dpkg -i *.deb
```

```
# 下载的所有依赖包*.deb
(base) supcon@supcon-System-Product-Name:~/alg/wdd/ssh_deb_dir/temp$ ls
adduser_3.118ubuntu5_all.deb                          libk5crypto3_1.19.2-2ubuntu0.10_amd64.deb
apt_2.4.15ubuntu0.1_amd64.deb                         libkeyutils1_1.6.1-2ubuntu3_amd64.deb
apt-utils_2.4.15ubuntu0.1_amd64.deb                   libkrb5-3_1.19.2-2ubuntu0.10_amd64.deb
binutils_2.38-4ubuntu2.12_amd64.deb                   libkrb5support0_1.19.2-2ubuntu0.10_amd64.deb
binutils-common_2.38-4ubuntu2.12_amd64.deb            libksba8_1.6.0-2ubuntu0.2_amd64.deb
binutils-x86-64-linux-gnu_2.38-4ubuntu2.12_amd64.deb  libldap-2.5-0_2.5.20+dfsg-0ubuntu0.22.04.1_amd64.deb
build-essential_12.9ubuntu3_amd64.deb                 libldap-common_2.5.20+dfsg-0ubuntu0.22.04.1_all.deb
bzip2_1.0.8-5ubuntu0.1_amd64.deb                      liblocale-gettext-perl_1.07-4build3_amd64.deb
ca-certificates_20260816ubuntu0.22.04.2_all.deb       liblsan0_12.3.0-1ubuntu1~22.04.3_amd64.deb
coreutils_8.32-4.1ubuntu1.4_amd64.deb                 liblz4-1_1.9.3-2build2_amd64.deb
cpp-11_11.4.0-1ubuntu1~22.04.3_amd64.deb              liblzma5_5.2.5-2ubuntu1.2_amd64.deb
cpp_4%3a11.2.0-1ubuntu1_amd64.deb                     libmd0_1.0.4-1build1_amd64.deb
debconf_1.5.79ubuntu1_all.deb                         libmpc3_1.2.1-2build1_amd64.deb
debconf-i18n_1.5.79ubuntu1_all.deb                    libmpfr6_4.1.0-3build3_amd64.deb
dirmngr_2.2.27-3ubuntu2.5_amd64.deb                   libncursesw6_6.3-2ubuntu0.3_amd64.deb
dpkg_1.21.1ubuntu2.6_amd64.deb                        libnettle8_3.7.3-1build2_amd64.deb
dpkg-dev_1.21.1ubuntu2.6_all.deb                      libnpth0_1.6-3build2_amd64.deb
fakeroot_1.28-1ubuntu1_amd64.deb                      libnsl2_1.3.0-2build2_amd64.deb
fontconfig-config_2.13.1-4.2ubuntu5_all.deb           libnsl-dev_1.3.0-2build2_amd64.deb
fonts-dejavu-core_2.37-2build1_all.deb                libnss-nis_3.1-0ubuntu6_amd64.deb
g++-11_11.4.0-1ubuntu1~22.04.3_amd64.deb              libnss-nisplus_1.3-0ubuntu6_amd64.deb
g++_4%3a11.2.0-1ubuntu1_amd64.deb                     libp11-kit0_0.24.0-6ubuntu0.1_amd64.deb
gcc-11_11.4.0-1ubuntu1~22.04.3_amd64.deb              libpam0g_1.4.0-11ubuntu2.8_amd64.deb
gcc-11-base_11.4.0-1ubuntu1~22.04.3_amd64.deb         libpam0g-dev_1.4.0-11ubuntu2.8_amd64.deb
gcc-12-base_12.3.0-1ubuntu1~22.04.3_amd64.deb         libpam-modules_1.4.0-11ubuntu2.8_amd64.deb
gcc_4%3a11.2.0-1ubuntu1_amd64.deb                     libpam-modules-bin_1.4.0-11ubuntu2.8_amd64.deb
gnupg_2.2.27-3ubuntu2.5_all.deb                       libpcre2-8-0_10.39-3ubuntu0.2_amd64.deb
gnupg-l10n_2.2.27-3ubuntu2.5_all.deb                  libperl5.34_5.34.0-3ubuntu1.10_amd64.deb
gnupg-utils_2.2.27-3ubuntu2.5_amd64.deb               libpng16-16_1.6.37-3ubuntu0.7_amd64.deb
gpg_2.2.27-3ubuntu2.5_amd64.deb                       libquadmath0_12.3.0-1ubuntu1~22.04.3_amd64.deb
gpg-agent_2.2.27-3ubuntu2.5_amd64.deb                 libreadline8_8.1.2-1_amd64.deb
gpgconf_2.2.27-3ubuntu2.5_amd64.deb                   libsasl2-2_2.1.27+dfsg2-3ubuntu1.2_amd64.deb
gpgsm_2.2.27-3ubuntu2.5_amd64.deb                     libsasl2-modules_2.1.27+dfsg2-3ubuntu1.2_amd64.deb
gpgv_2.2.27-3ubuntu2.5_amd64.deb                      libsasl2-modules-db_2.1.27+dfsg2-3ubuntu1.2_amd64.deb
gpg-wks-client_2.2.27-3ubuntu2.5_amd64.deb            libseccomp2_2.5.3-2ubuntu3~22.04.1_amd64.deb
gpg-wks-server_2.2.27-3ubuntu2.5_amd64.deb            libselinux1_3.3-1build2_amd64.deb
init-system-helpers_1.62_all.deb                      libsemanage2_3.3-1build2_amd64.deb
krb5-locales_1.19.2-2ubuntu0.10_all.deb               libsemanage-common_3.3-1build2_all.deb
libacl1_2.3.1-1_amd64.deb                             libsepol2_3.3-1build1_amd64.deb
libalgorithm-diff-perl_1.201-1_all.deb                libsmartcols1_2.37.2-4ubuntu3.6_amd64.deb
libalgorithm-diff-xs-perl_0.04-6build3_amd64.deb      libsqlite3-0_3.37.2-2ubuntu0.8_amd64.deb
libalgorithm-merge-perl_0.08-3_all.deb                libssl3_3.0.2-0ubuntu1.30_amd64.deb
libapt-pkg6.0_2.4.15ubuntu0.1_amd64.deb               libssl-dev_3.0.2-0ubuntu1.30_amd64.deb
libasan6_11.4.0-1ubuntu1~22.04.3_amd64.deb            libstdc++-11-dev_11.4.0-1ubuntu1~22.04.3_amd64.deb
libassuan0_2.5.5-1build1_amd64.deb                    libstdc++6_12.3.0-1ubuntu1~22.04.3_amd64.deb
libatomic1_12.3.0-1ubuntu1~22.04.3_amd64.deb          libsystemd0_249.11-0ubuntu3.23_amd64.deb
libattr1_1%3a2.5.1-1ubuntu0.1_amd64.deb               libtasn1-6_4.18.0-4ubuntu0.2_amd64.deb
libaudit1_1%3a3.0.7-1ubuntu0.1_amd64.deb              libtext-charwidth-perl_0.04-10build3_amd64.deb
libaudit-common_1%3a3.0.7-1ubuntu0.1_all.deb          libtext-iconv-perl_1.7-7build3_amd64.deb
libbinutils_2.38-4ubuntu2.12_amd64.deb                libtext-wrapi18n-perl_0.06-9_all.deb
libbrotli1_1.0.9-2ubuntu0.1_amd64.deb                 libtiff5_4.3.0-6ubuntu0.13_amd64.deb
libbsd0_0.11.5-1_amd64.deb                            libtinfo6_6.3-2ubuntu0.3_amd64.deb
libbz2-1.0_1.0.8-5ubuntu0.1_amd64.deb                 libtirpc3_1.3.2-2ubuntu0.1_amd64.deb
libc6_2.35-0ubuntu3.18_amd64.deb                      libtirpc-common_1.3.2-2ubuntu0.1_all.deb
libc6-dev_2.35-0ubuntu3.18_amd64.deb                  libtirpc-dev_1.3.2-2ubuntu0.1_amd64.deb
libcap2_1%3a2.44-1ubuntu0.22.04.3_amd64.deb           libtsan0_11.4.0-1ubuntu1~22.04.3_amd64.deb
libcap-ng0_0.7.9-2.2build3_amd64.deb                  libubsan1_12.3.0-1ubuntu1~22.04.3_amd64.deb
libcc1-0_12.3.0-1ubuntu1~22.04.3_amd64.deb            libudev1_249.11-0ubuntu3.23_amd64.deb
libc-dev-bin_2.35-0ubuntu3.18_amd64.deb               libunistring2_1.0-1_amd64.deb
libc-devtools_2.35-0ubuntu3.18_amd64.deb              libuuid1_2.37.2-4ubuntu3.6_amd64.deb
libcom-err2_1.46.5-2ubuntu1.2_amd64.deb               libwebp7_1.2.2-2ubuntu0.22.04.2_amd64.deb
libcrypt1_1%3a4.4.27-1_amd64.deb                      libx11-6_2%3a1.7.5-1ubuntu0.4_amd64.deb
libcrypt-dev_1%3a4.4.27-1_amd64.deb                   libx11-data_2%3a1.7.5-1ubuntu0.4_all.deb
libctf0_2.38-4ubuntu2.12_amd64.deb                    libxau6_1%3a1.0.9-1build5_amd64.deb
libctf-nobfd0_2.38-4ubuntu2.12_amd64.deb              libxcb1_1.14-3ubuntu3_amd64.deb
libdb5.3_5.3.28+dfsg1-0.8ubuntu3_amd64.deb            libxdmcp6_1%3a1.1.3-0ubuntu5_amd64.deb
libdeflate0_1.10-2_amd64.deb                          libxpm4_1%3a3.5.12-1ubuntu0.22.04.4_amd64.deb
libdpkg-perl_1.21.1ubuntu2.6_all.deb                  libxxhash0_0.8.1-1_amd64.deb
libexpat1_2.4.7-1ubuntu0.9_amd64.deb                  libzstd1_1.4.8+dfsg-3build1_amd64.deb
libfakeroot_1.28-1ubuntu1_amd64.deb                   linux-libc-dev_5.15.0-204.214_amd64.deb
libffi8_3.4.2-4_amd64.deb                             lsb-base_11.1.0ubuntu4_all.deb
libfile-fcntllock-perl_0.22-3build7_amd64.deb         lto-disabled-list_24_all.deb
libfontconfig1_2.13.1-4.2ubuntu5_amd64.deb            make_4.3-4.1build1_amd64.deb
libfreetype6_2.11.1+dfsg-1ubuntu0.4_amd64.deb         manpages_5.10-1ubuntu1_all.deb
libgcc-11-dev_11.4.0-1ubuntu1~22.04.3_amd64.deb       manpages-dev_5.10-1ubuntu1_all.deb
libgcc-s1_12.3.0-1ubuntu1~22.04.3_amd64.deb           netbase_6.3_all.deb
libgcrypt20_1.9.4-3ubuntu3.3_amd64.deb                openssl_3.0.2-0ubuntu1.30_amd64.deb
libgd3_2.3.0-2ubuntu2.3_amd64.deb                     passwd_1%3a4.8.1-2ubuntu2.2_amd64.deb
libgdbm6_1.23-1_amd64.deb                             patch_2.7.6-7build2_amd64.deb
libgdbm-compat4_1.23-1_amd64.deb                      perl_5.34.0-3ubuntu1.10_amd64.deb
libgmp10_2%3a6.2.1+dfsg-3ubuntu1_amd64.deb            perl-base_5.34.0-3ubuntu1.10_amd64.deb
libgnutls30_3.7.3-4ubuntu1.9_amd64.deb                perl-modules-5.34_5.34.0-3ubuntu1.10_all.deb
libgomp1_12.3.0-1ubuntu1~22.04.3_amd64.deb            pinentry-curses_1.1.1-1build2_amd64.deb
libgpg-error0_1.43-3_amd64.deb                        readline-common_8.1.2-1_all.deb
libgpg-error-l10n_1.43-3_all.deb                      rpcsvc-proto_1.4.2-0ubuntu6_amd64.deb
libgpm2_1.20.7-10build1_amd64.deb                     sensible-utils_0.0.17_all.deb
libgssapi-krb5-2_1.19.2-2ubuntu0.10_amd64.deb         tar_1.34+dfsg-1ubuntu0.1.22.04.6_amd64.deb
libhogweed6_3.7.3-1build2_amd64.deb                   ubuntu-keyring_2021.03.26_all.deb
libidn2-0_2.3.2-2build1_amd64.deb                     ucf_3.0043_all.deb
libisl23_0.24-2build1_amd64.deb                       uuid-runtime_2.37.2-4ubuntu3.6_amd64.deb
libitm1_12.3.0-1ubuntu1~22.04.3_amd64.deb             xz-utils_5.2.5-2ubuntu1.2_amd64.deb
libjbig0_2.1-3.1ubuntu0.22.04.1_amd64.deb             zlib1g_1%3a1.2.11.dfsg-2ubuntu9.2_amd64.deb
libjpeg8_8c-2ubuntu10_amd64.deb                       zlib1g-dev_1%3a1.2.11.dfsg-2ubuntu9.2_amd64.deb
libjpeg-turbo8_2.1.2-0ubuntu1_amd64.deb
```

### 3.openssh 源码编译

```
tar -zxvf openssh-10.6p1.tar.gz

./configure \
  --prefix=/usr/local/openssh-10.6 \
  --sysconfdir=/etc/ssh \
  --with-ssl-dir=/usr \
  --with-pam \
  --with-zlib

# 如果需要掩藏openssh的版本信息，需要修改文件version.h 中字段 SSH_VERSION
make
sudo make install

sudo /usr/local/openssh-10.6/bin/ssh-keygen -t rsa -f /etc/ssh/10.6/ssh_host_rsa_key -N ''
sudo /usr/local/openssh-10.6/bin/ssh-keygen -t ecdsa -f /etc/ssh/10.6/ssh_host_ecdsa_key -N ''
sudo /usr/local/openssh-10.6/bin/ssh-keygen -t ed25519 -f /etc/ssh/10.6/ssh_host_ed25519_key -N ''
sudo /usr/local/openssh-10.6/bin/ssh-keygen -t mldsa44-ed25519 -f /etc/ssh/10.6/ssh_host_mldsa44_ed25519_key -N ''
```

### 4.开发服务

说明：创建文件ssh-10.6.service，将openssh弄成开机自启。

```
vim /etc/systemd/system/ssh-10.6.service

添加以下内容：
	[Unit]
    Description=OpenSSH 10.6 server (isolated)
    After=network.target

    [Service]
    Type=notify
    ExecStart=/usr/local/openssh-10.6/sbin/sshd -D $SSHD_OPTS
    ExecReload=/bin/kill -HUP $MAINPID
    KillMode=process
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

sudo systemctl stop ssh
sudo systemctl disable ssh

sudo systemctl start ssh-10.6
sudo systemctl enable ssh-10.6

# 查看openssh版本
/usr/local/openssh-10.6/bin/ssh -V
```



