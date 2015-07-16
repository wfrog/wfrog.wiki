| **Vendor**| **Model** | **Link** | **Maturity** | **Auto-Detect** | **Driver** | **Notes** | **Linux** | **Windows** |
|:----------|:----------|:---------|:-------------|:----------------|:-----------|:----------|:----------|:------------|
| **Ambient Weather** | WS1080 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| **Davis** | VantagePro | Serial / USB? | High | No | !vantagepro2 | | Yes | ? |
| | VantagePro2 | Serial / USB? | High | No | !vantagepro2 | | Yes | ? |
| **Elecsa** | AstroTouch 6975 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| **Fine Offset Electronics** | WH1080, WH1080PC | USB | Medium | No | !wh1080 | *2 | Yes | ? |
| | WH1081 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| | WH1090 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| | WH1091 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| | WH2080 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| | WH2081 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| <b>Freetec</b> | PX1117 | USB | Medium | No | !wh1080 |*1 | Yes | ? |
| <b>LaCrosse</b> | WS2300 | Serial | Low | No | !ws2300 | *3 | Yes | ? |
| | WS28xx, C86234 | USB | Low | Yes | !ws28xx | *4 | Yes | ? |
| <b>Oregon Scientific</b> | WMR100N | USB | High | Yes? | !wmrs200 | | Yes | ? |
| | WMR88A | USB | High | Yes? | !wmrs200 | *5 | Yes | ? |
| | WMR200 | USB | High | Yes | !wmr200 | | Yes | ? |
| | WMRS200 | USB | High | Yes | !wmrs200 | | Yes | Yes |
| | WMR928NX | Serial | High | No | !wmr928x | | Yes | ? |
| <b>PCE</b> | FWS20 | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| <b>Scientific Sales</b> | Pro Touch Screen Weather Station | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| <b>TFA Dostmann</b> | Primus | USB | Low | Yes | !ws28xx | *6 | Yes | ? |
| <b>Topcom National Geographic</b> | 265NE | USB | Medium | No | !wh1080 | *1 | Yes | ? |
| <b>Watson</b> | W8681 | USB | Medium | No | !wh1080 | *1 | Yes | ? |

Notes:
  1. See Fine Offset Electronics WH1080
  2. Needs third party pywws library (http://code.google.com/p/pywws/downloads/list). Install it as root with setup.py</code>.
  3. Needs third party ws2300 library (<a href='http://ace-host.stuart.id.au/russell/files/ws2300/'>http://ace-host.stuart.id.au/russell/files/ws2300/</a>). Run <code>sudo ./setup.py install</code> to make it visible to wfrog.
  4. Needs third party ws28xx library (<a href='https://github.com/dpeddi/ws-28xx/'>https://github.com/dpeddi/ws-28xx/</a>)
  5. Seems to return always the same value for gust and avg wind (see <a href='https://code.google.com/p/wfrog/issues/detail?id=117'>issue 117</a>)
  6. See La Crosse ws28xx
 

Maturity level:
  * High: Users are actively using it.
  * Medium: Reported to be working.
  * Low: Support has been recently implemented.

Note that some USB drivers in Linux need to be run as root.