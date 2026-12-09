Last login: Wed Dec  9 09:25:32 on ttys011
sivaaprasannaar@Sivaas-MacBook-Air ~ % connect-aws 
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1018-aws aarch64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec  9 04:01:51 UTC 2026

  System load:  0.17               Temperature:           -273.1 C
  Usage of /:   48.0% of 18.33GB   Processes:             151
  Memory usage: 54%                Users logged in:       0
  Swap usage:   0%                 IPv4 address for ens5: 172.31.34.38

 * Ubuntu Pro delivers the most comprehensive open source security and
   compliance features.

   https://ubuntu.com/aws/pro

Expanded Security Maintenance for Applications is not enabled.

17 updates can be applied immediately.
To see these additional updates run: apt list --upgradable

2 additional security updates can be applied with ESM Apps.
Learn more about enabling ESM Apps service at https://ubuntu.com/esm


Last login: Tue Dec  8 16:50:54 2026 from 115.96.0.43
ubuntu@ip-172-31-34-38:~$ sudo journalctl -u steadfast-api --since "1 hour ago"
Dec 09 03:30:36 ip-172-31-34-38 systemd[1]: Started steadfast-api.service - Steadfast API (Flattrade production trading>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: Server-side stop-loss/target: LIVE
Dec 09 03:30:40 ip-172-31-34-38 env[913]: No valid Flattrade session found in the database; login required
Dec 09 03:30:40 ip-172-31-34-38 env[913]: Server is running on http://127.0.0.1:3001
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"broker_reconciliation_cycle","cycleId":"3b04239b-f116-481e-b8dc-c15>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: 3:30:40 AM  Sending Flattrade websocket data
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"api_request","requestId":"40218d4c-df6c-487d-83c9-36a4ac7e2d60","me>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: Connection closed
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"api_outbound","requestId":null,"destination":"other","endpoint":"ot>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: File Bfo_Index_Derivatives.csv is downloading.
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"api_outbound","requestId":null,"destination":"other","endpoint":"ot>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: File Nfo_Index_Derivatives.csv is downloading.
Dec 09 03:30:40 ip-172-31-34-38 env[913]: Files for flattrade updated successfully.
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"api_outbound","requestId":null,"destination":"shoonya_api","endpoin>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: File BFO_symbols.txt.zip is downloading.
Dec 09 03:30:40 ip-172-31-34-38 env[913]: {"event":"api_outbound","requestId":null,"destination":"shoonya_api","endpoin>
Dec 09 03:30:40 ip-172-31-34-38 env[913]: File NFO_symbols.txt.zip is downloading.
Dec 09 03:30:40 ip-172-31-34-38 env[913]: Files for shoonya updated successfully.
Dec 09 03:30:42 ip-172-31-34-38 env[913]: 3:30:42 AM  Sending Flattrade websocket data
Dec 09 03:30:42 ip-172-31-34-38 env[913]: {"event":"api_request","requestId":"f66401dd-6934-45f6-9bef-24e48ecbfeec","me>
Dec 09 03:30:45 ip-172-31-34-38 env[913]: 3:30:45 AM  Sending Flattrade websocket data
Dec 09 03:30:45 ip-172-31-34-38 env[913]: {"event":"api_request","requestId":"15f99526-fba2-45a1-b65f-1e6de607a79e","me>
Dec 09 03:30:46 ip-172-31-34-38 env[913]: {"event":"broker_reconciliation_cycle","cycleId":"b102d988-8bba-40cb-ad18-792>
Dec 09 03:30:55 ip-172-31-34-38 env[913]: 3:30:55 AM  Sending Flattrade websocket data
Dec 09 03:30:55 ip-172-31-34-38 env[913]: {"event":"api_request","requestId":"663dc029-d160-49f7-9ae9-0b1081a33019","me>
Dec 09 03:30:55 ip-172-31-34-38 env[913]: {"event":"broker_reconciliation_cycle","cycleId":"a009fee5-c92d-48dd-8c35-f6e>
Dec 09 03:31:10 ip-172-31-34-38 env[913]: {"event":"broker_reconciliation_cycle","cycleId":"ad0f5a41-63df-4ab4-b0c3-988>
Dec 09 03:31:12 ip-172-31-34-38 env[913]: 3:31:12 AM  Sending Flattrade websocket data
Dec 09 03:31:12 ip-172-31-34-38 env[913]: {"event":"api_request","requestId":"6e2d059a-2af7-46a5-ae00-455f74504dbf","me>
lines 1-29
