```sh
#para identificar wifi en terminal Linux
   ~ iwconfig
lo        no wireless extensions.

enp2s0    no wireless extensions.

#name
wlan0     IEEE... 
   
   ~ 
```

```python
    powerline('color3', 'color4'),

    icon(bg="color3", text=' '),  # Icon: nf-fa-feed
    
    # widget.Net(**base(bg='color3'), interface='wlp2s0'),
    widget.Net(**base(bg='color3'), interface='wlan0'),

    powerline('color2', 'color3'),
```