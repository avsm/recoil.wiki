## Bytemark

    punk.recoil.org 46.43.42.133
    monk.recoil.org 46.43.42.132

    decks.openmirage.org    46.43.42.134  ; HTTP only, no HTTPS service running
    www.openmirage.org      46.43.42.135  ; TCP/80 redirects to https://mirage.io
    mirage.io               46.43.42.136
    mort.io                 46.43.42.137
    uni-ns1.recoil.org      46.43.42.138  ; name server on punk for unikernels -- no ping response
    uni-ns2.recoil.org      46.43.42.139  ; name server on monk for unikernels -- no ping response
    <free>                  46.43.42.140
    jon.recoil.org          46.43.42.141
    tutorial.openmirage.org 46.43.42.142  ; HTTP only, no HTTPS service running 

our total range:

    46.43.42.128 - 46.43.42.255
    netmask 255.255.255.128
    broadcast 46.43.42.255
    gateway 46.43.42.129

our new range is 46.43.42.128/28

    46.43.42.132 - 46.43.42.142
    netmask 255.255.255.240
    broadcast 46.43.42.143
    gateway 46.43.42.129