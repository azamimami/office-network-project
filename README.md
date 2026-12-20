# Küçük Ofis Ağı: VLAN, Router-on-a-Stick, DHCP, ACL ve SSH

Cisco Packet Tracer ile tasarlanmış, VLAN'larla bölünmüş ve temel güvenlik önlemleri uygulanmış küçük bir ofis ağı.
Proje, ağ temellerini uygulayarak öğrenmek amacıyla bölüm bölüm geliştirildi.

![Topoloji](docs/topoloji.png)

## Neler var?

- 3 ayrı VLAN: Yönetim, Satış, Misafir
- Switch'ler arası ve router'a giden **802.1Q trunk** hatları
- **Router-on-a-stick** ile VLAN'lar arası yönlendirme
- Router üzerinde **DHCP** (her VLAN için ayrı havuz)
- Kablosuz **misafir ağı** (WPA2-PSK), VLAN 30'a bağlı
- **ACL** ile misafir ağının şirket ağlarından izole edilmesi
- **SSH** ile şifreli yönetim, Telnet kapalı, erişim sadece Yönetim ağından

## Senaryo

Hayali bir emlak ofisi. Üç grubun birbirinden ayrılması gerekiyor:

| Grup | Açıklama |
|---|---|
| Yönetim | Sunucu ve yönetim bilgisayarları |
| Satış | Çalışan bilgisayarları |
| Misafir | Müşteri Wi-Fi'ı, şirket ağını görmemeli |

## Cihazlar

| Cihaz | Model | Ad |
|---|---|---|
| Router | 2911 | R1 |
| Switch | 2960 | SW1, SW2 |
| Access Point | AccessPoint-PT | AP1 |
| Sunucu | Server-PT | SRV1 |
| Yönetim PC'leri | PC | PC-Yonetim1, PC-Yonetim2 |
| Satış PC'leri | PC | PC-Satis1 ... PC-Satis4 |
| Misafir cihazları | Laptop (WPC300N kablosuz kart), Smartphone | Laptop-Misafir, Telefon-Misafir |

## IP ve VLAN planı

| VLAN | Ad | Ağ | Gateway | DHCP aralığı |
|---|---|---|---|---|
| 10 | YONETIM | 192.168.10.0/24 | 192.168.10.1 | .11 - .254 |
| 20 | SATIS | 192.168.20.0/24 | 192.168.20.1 | .11 - .254 |
| 30 | MISAFIR | 192.168.30.0/24 | 192.168.30.1 | .11 - .254 |

Her ağda `.1 - .10` aralığı DHCP'den hariç tutuldu. Bu aralık gateway ve sabit IP'li cihazlara ayrıldı.

| Cihaz | Sabit IP |
|---|---|
| SRV1 | 192.168.10.2 |
| SW1 (yönetim arayüzü) | 192.168.10.3 |
| SW2 (yönetim arayüzü) | 192.168.10.4 |

## Kablolama

Kablo türü: Copper Straight-Through.

| Bağlantı | Uç 1 | Uç 2 |
|---|---|---|
| R1 - SW1 | R1 Gi0/0 | SW1 Gi0/1 (trunk) |
| SW1 - SW2 | SW1 Gi0/2 | SW2 Gi0/1 (trunk) |
| PC-Yonetim1, PC-Yonetim2, SRV1 | SW1 Fa0/1, Fa0/2, Fa0/3 | VLAN 10 |
| PC-Satis1, PC-Satis2, PC-Satis3 | SW2 Fa0/1, Fa0/2, Fa0/3 | VLAN 20 |
| AP1 | SW2 Fa0/4 | VLAN 30 |
| PC-Satis4 | SW2 Fa0/5 | VLAN 20 |

Laptop ve Smartphone, AP1'e kablosuz bağlanır.

## Yapılandırma özeti

### Temel ayarlar

Tüm cihazlarda: `hostname`, `no ip domain-lookup`, `enable secret`, `service password-encryption`, konsol hattında `login`, `banner motd`.

### VLAN ve trunk

- SW1 ve SW2'de VLAN 10, 20, 30 oluşturuldu.
- Uç cihaz portları access, switch'ler arası ve router'a giden portlar trunk.

### Router-on-a-stick (R1)

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

### DHCP (R1)

Üç havuz: YONETIM, SATIS, MISAFIR. Her havuzda `network`, `default-router` ve `dns-server` tanımlı. `ip dhcp excluded-address` ile her ağın `.1 - .10` aralığı hariç tutuldu.

### Misafir Wi-Fi (AP1)

- SSID: `Ofis-Misafir`
- Güvenlik: WPA2-PSK, AES
- AP1, VLAN 30'a atanmış switch portuna bağlı olduğu için Wi-Fi cihazları otomatik olarak misafir ağına düşer.

### ACL: misafir izolasyonu (R1)

```
ip access-list extended MISAFIR-IN
 5 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 10 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 20 permit ip any any
interface GigabitEthernet0/0.30
 ip access-group MISAFIR-IN in
```

### SSH ve yönetim erişimi (R1, SW1, SW2)

- Alan adı, yerel kullanıcı hesabı, RSA anahtarı, `ip ssh version 2`
- `line vty` altında `login local` ve `transport input ssh` (Telnet kapalı)
- Switch'lere `interface vlan 10` altında yönetim IP'si verildi
- Yönetime sadece Yönetim ağından erişim:

```
ip access-list standard YONETIM-SSH
 permit 192.168.10.0 0.0.0.255
 deny any
line vty 0 4          ! switch'lerde 0 15
 access-class YONETIM-SSH in
```

## Test sonuçları

| Test | Sonuç |
|---|---|
| PC - kendi gateway'i | Başarılı |
| Satış -> Yönetim (ACL öncesi) | Başarılı, paket router'dan geçti (TTL=127) |
| DHCP | PC'ler `.11` ve üstünden adres aldı |
| Satış -> sunucu | Başarılı |
| Misafir -> sunucu (ACL öncesi) | Erişim vardı, güvenlik açığı |
| Misafir -> Yönetim ve Satış (ACL sonrası) | Engellendi |
| Misafir -> kendi gateway'i | Çalışıyor |
| SSH: Yönetim ağından | Başarılı |
| SSH: Satış ve Misafir ağından | Reddedildi |
| Telnet | Giriş yapılamıyor |

## Öğrenilenler

- VLAN tek başına güvenlik sağlamaz. VLAN'lar arası trafiği router geçirir, kontrolü ACL yapar.
- ACL kuralları yukarıdan aşağıya okunur. Araya kural eklemek için satır numarası kullanılır.
- `ip access-group` arayüze, `access-class` ise cihazın kendi uzaktan erişim hatlarına uygulanır.
- Önce bağlantıyı doğrulayıp sonra kısıtlama eklemek, sorunun kaynağını bulmayı kolaylaştırır.
- TTL değerinden yol çıkarılabilir: 128 aynı ağ, 127 bir router geçilmiş, 255 cevabı Cisco cihazı vermiş.

## Planlanan geliştirmeler

- Port security (MAC adresi sınırlama)
- Kullanılmayan portların kapatılması
- NAT ile internete çıkış

## Repo yapısı

```
.
├── README.md
├── ofis-agi.pkt          # Packet Tracer proje dosyası
├── docs/
│   └── topoloji.png      # Topoloji ekran görüntüsü
└── configs/
    ├── R1.txt
    ├── SW1.txt
    └── SW2.txt           # show running-config çıktıları (şifreler gizlenmiş)
```

## Nasıl açılır?

`ofis-agi.pkt` dosyasını Cisco Packet Tracer ile açın.

> Bu proje öğrenme amaçlı bir laboratuvar çalışmasıdır. Yapılandırmadaki şifreler gerçek ağlarda kullanılmamalıdır.
