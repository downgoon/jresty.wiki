# RSA in openssl

## 生成密钥

生成**私钥**，秘钥的文件格式为pem：
``` bash
$ openssl genrsa -out prikey.pem 1024
```
其中的``1024`` 表示秘钥长度是1024bit。你也可以选512，以便加密解密计算快点，但安全性差点。

用**私钥**导出**公钥**，同样是pem格式。顺便说一下，ssh登陆的``id_rsa``和``id_rsa.pub``，前者是pem格式，后者**不是**pem格式。

``` bash
$ openssl rsa -in prikey.pem -pubout -out pubkey.pem
```

## 私钥签名

```
$ echo "abcd" | openssl rsautl -sign -inkey prikey.pem | openssl base64 > sign.txt
```

对字符串“abcd” 用私钥 ``prikey.pem`` 签名，并对不可见的密文用base64编码，写入文件 sign.txt 中。

```
$ cat sign.txt
J0AYSuiz2pxYaGwa7Lkm/dvHr9oHyj1/wJhDFpCD3YZ8dXIECnz9fMEzYBcc/U7s
7Z57veduYqYJ1bkLrRUq/VPrwH+TA5XIA2YS6IvgKBpA2rBwnuBFtI/DBmSQBxCM
Z8oIIcI3MZNeW4BIne88vv0EAiF0wkRX9w9oMVkmWrE=
```

注: Base64编码默认每32字节（64字符）换行一次。

## 公钥验签（解签）

```
$ cat sign.txt | openssl base64 -d | openssl rsautl -verify -inkey pubkey.pem -pubin
abcd
```

## 附录1：秘钥对

- 私钥 ``prikey.pem`` 如下：

```
$ cat prikey.pem
-----BEGIN RSA PRIVATE KEY-----
MIICXAIBAAKBgQCnu/6+yU0T2O7k7+0Pjc3CjdVpvnU0lU9zgLvAVqogE5gBnVAm
KUP5ncXLuxiuYWlhPRZKpvOd4nVfF1asjIQQLvWyuDMGMMeesRh5MYee/LKdLZAW
nUG44/8aGx/zLCp6kfzXSnAYvjCLmkXR4qhb38iK/jb0QSQQF8HJ5nxgzQIDAQAB
AoGAcBCwcLN5pcsIQTjzf7LUSCoO7elr0Uf4n0jhJ+4/F9M/ecSq6fQkEEATCLzm
DovSpj70B8hnd5L3rCKhrALtr/TXAI4nrWrE8e8zOMYSAsIH1Nlqx7zNniEb3alq
Fr1YNWYiXoDKp9bqZxPF4mewagHJzen0zPItHcboZO/JQpkCQQDdCMITCLu++yWo
H7711d2s82Ctw5gCdLXPDAhD04J733VMG68D7Q/if3MpkZLSs68ietnsV1WKIIsf
MN6p1xiDAkEAwkS/gOE16JmRaiK30RseNspLANL6QFuAFwfqCpwm7lfv8UfDAVbv
i3mKe7ykGycw+iH+7L5J+uGECQ1z6AhAbwJAUhEnZcPPWZiMIcEvuL0gYk+27K17
qiXFP0u7YduNTgro1UpOEAob5L/ndV6sgfjfJNEySpMemnt8zCbr9Wl8mwJAVXHZ
bP0hMdoBjFYS1UUBKAYXsRgae54DG54egWYm9WP2JAB1M6yiFY1yrHPPFiZJs2qq
bkRP06nG4hhpp1+hvwJBAJzOSLkQnEcAC49OEcYgChUQUONKRY8+/oQa02PZOOPY
RvKwnPr/swwKENnGQYWwEx/wdZo6IoHCKaSwiJ2gg40=
-----END RSA PRIVATE KEY-----
```

- 公钥 ``pubkey.pem`` 如下：

```
$ cat pubkey.pem
-----BEGIN PUBLIC KEY-----
MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCnu/6+yU0T2O7k7+0Pjc3CjdVp
vnU0lU9zgLvAVqogE5gBnVAmKUP5ncXLuxiuYWlhPRZKpvOd4nVfF1asjIQQLvWy
uDMGMMeesRh5MYee/LKdLZAWnUG44/8aGx/zLCp6kfzXSnAYvjCLmkXR4qhb38iK
/jb0QSQQF8HJ5nxgzQIDAQAB
-----END PUBLIC KEY-----
```

