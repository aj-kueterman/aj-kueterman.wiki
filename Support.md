Links and other useful information about Support.

## Tools

* [Echo Correlation ID lookup](https://echo.kroger.com/corrid/#/)
* [Dynatrace](https://tgo745.dynatrace-managed.com/e/7571065c-f052-471e-a3d7-f99d529548bb/#usersearchoverview;gtf=-24h;gf=7052908052740142986)
* [Beskar Support ticket lookup for macOS](https://github.com/krogertechnology/native-ios-banner-Beskar)
* [Infra Ticket lookup](http://infra.kroger.com/associate) (must open in IE through Citrix)
* [Kroger Customer Insights (KCI)](https://ecsb.kroger.com/kci/) 
* Rancher
  * NonProd: 
    * https://rch-cdc-cxnonprod.kroger.com/
    * https://rch-hdc-cxnonprod.kroger.com/
  * Prod: 
    * https://rch-cdc-cxprod.kroger.com/
    * https://rch-hdc-cxprod.kroger.com/

## Dashboards
Dashboards and saved queries from [Echo](https://echo-digital.kroger.com/) or Grafana that are helpful for troubleshooting.

### Membership

* [Memberships and Payments A-Layer Dashboard](https://echo-digital.kroger.com/kibana/goto/f7b2bd92c5f944ba8b856f9b84c234b3)

### Fuel Points

* [Rewards Service Dashboard](https://echo.kroger.com/kibana/goto/538fec58a587e5357c2488c777ed3214)
* [Rewards MSL errors](https://echo-digital.kroger.com/kibana/goto/6e376584b987583869655b85576e33c9)

### Community Rewards

* [Mobile Community Rewards Health](https://echo.kroger.com/kibana/app/dashboards#/view/47e2ec00-3dbc-11e8-9c4f-d771fbe53144?_g=(filters%3A!()%2CrefreshInterval%3A(pause%3A!t%2Cvalue%3A60000)%2Ctime%3A(from%3Anow-15m%2Cto%3Anow)))

### Mobile Rewards

* [Mobile Rewards Health](https://echo.kroger.com/kibana/app/dashboards#/view/AWHTiHErblIq2ttWIe6z?_g=(filters%3A!()%2CrefreshInterval%3A(pause%3A!t%2Cvalue%3A60000)%2Ctime%3A(from%3Anow-15m%2Cto%3Anow)))

### Android Client

* [Android Stats](http://10.139.116.122:3000/d/QiPlst77k/kroger-android?orgId=1)

## General Echo Logs

### Rewards Apex

* [Proxy Level](https://echo-digital.kroger.com/kibana/goto/c551a9bbb57e0df538c9dce4ee496385)
* [Atlas (Apex) Level](https://echo-digital.kroger.com/kibana/goto/34eca09621f1cd2f1660c462cd471a5b)

## Setup
Some setup notes, macOS only.

### P3 & P4 Support tickets

* Download Citrix Workspace from Kroger Self Service
* Request access to IE - `jcs000-ctx-ie` - via your Scrum master if you don't already
* Open Citrix Workspace (or the web [landing page](https://citrix.kroger.com/Citrix/CitrixWeb/))
* Open IE and navigate to [http://infra.kroger.com/associate](http://infra.kroger.com/associate)
* Choose the `APP-MWT-LoyaltyRewards` group

### Dynatrace access

Get your scrum master to request you Dynatrace access. The ones they request (at least within Samwise):

* `jcs000-ctx-ie`
* `jcs000-echo-svc-payments`
* `jcs000-esbg-support-5236`

## More Information

* [Samwise Support Wiki](https://teams.microsoft.com/l/channel/19%3A473a90acdef248b59027fd55837123f6%40thread.tacv2/tab%3A%3A01123fdb-a586-4851-9e80-e330762526af?groupId=38307940-93df-4056-b643-00e79b4d486d&tenantId=8331e14a-9134-4288-bf5a-5e2c8412f074)
* [P3/P4 Support](https://github.com/aj-kueterman/aj-kueterman/wiki/P3-&-P4-Support)
* [Echo Getting Started Guides](https://confluence.kroger.com/confluence/display/DCI/General+how-to+Videos)