# インストールUSBストレージの作成手順のハマり
* [Ubuntu 18.04.5 LTS (Bionic Beaver)](https://releases.ubuntu.com/18.04/)
* USBメモリがなくSSDのUSBストレージを利用
* rufusがSSDをサポートしていないという情報を元に他のUSBメモリ書き込みツールを使用→レガシーモードで書き込まれた模様
* インストールするもubuntuがbootloaderに登録されず起動できない
* UEFIモードで起動しないインストーラでインストールすると[レガシーモードになる](https://www.archlinux.site/2018/02/uefiubuntuubuntu-1604-lts.html)
* rufusでSSDドライブを指定できることがわかりそれで試してみる。その際GPT、UEFIを指定すること。
* rufusのファイルシステムの設定でNTFSだとgrubしか起動しない→拡張FAT32を指定してようやくうまくいった

# 参考情報
* https://qiita.com/bonotake/items/622434c50b0c45a746c6
* https://www.archlinux.site/2018/02/uefiubuntuubuntu-1604-lts.html
* https://michisugara.jp/csm_secureboot
* https://freesoft.tvbok.com/tips/efi_installation/about_secure_boot.html
* http://bluearth.cocolog-nifty.com/blog/2018/08/linux-2018bios-.html
* https://kledgeb.blogspot.com/2018/04/ubuntu-1804-96-ubuntu.html
* https://michisugara.jp/csm_secureboot