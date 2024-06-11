# How to add the Community Marketplace to OpenNebula

OpenNebula Community Marketplace provides a simple way to integrate your cloud with popular application/image providers created by OpenNebula Community. Think of them as external datastores (more info on marketplaces and appliances can be found [here](https://docs.opennebula.io/6.8/marketplace/index.html)).

Please, find below a set of steps need to be performed either via graphical web interface or command line one to add a community marketplace to an OpenNebula deployment.

## Sunstone
To add the OpenNebula Community Marketplace (CM) via OpenNebula graphical web interface called FireEdge Sunstone, please, perform the following steps.

Log into Firedge Sunstone web interface as oneadmin user.

Go to “**Storage**” -> “**Marketplaces**”:
![fireedge_marketplace_screenshot_20240530_194331](https://github.com/OpenNebula/marketplace-community/assets/148052264/a0ee297b-c26e-467c-b9e1-de2d20363555)

Click on “+” button:
![fireedge_marketplace_create_Screenshot_20240530_194420](https://github.com/OpenNebula/marketplace-community/assets/148052264/a73e8ddd-f37c-4d7b-a198-90457dae2111)

Provide the values for "**Name**" (e.g. "OpenNebula Community"), "**Description**" (e.g. "OpenNebula Community MarketPlace") and "**Storage backend**" ("OpenNebula Systems" has to be chosen) fields. Then click on the "**Next**" button located at the right top corner of the screen as shown on the picture below:
![fireedge_marketplace_create_fields_step1_Screenshot_20240530_194700](https://github.com/OpenNebula/marketplace-community/assets/148052264/aabb7c81-7dd4-4f2b-8648-ee53a9fdc375)

Specify ``https://community-marketplace.opennebula.io/`` (please, note trailing '/' at the end of URL) in the "**Endpoint URL for marketplace**" field and click "**Finish**" button:
![fireedge_marketplace_create_fields_step2_Screenshot_20240530_194700](https://github.com/OpenNebula/marketplace-community/assets/148052264/3a357b8e-bc2b-46ce-bac5-9ce1405377aa)

After all these steps the OpenNebula Community Marketplace should appear in the list of available marketplaces:
![fireedge_community-marketplace_result_Screenshot_20240530_195310](https://github.com/OpenNebula/marketplace-community/assets/148052264/ffb28eff-8b59-405a-b43f-2916f16e702b)


## CLI
Create config file for community-marketplace:
```bash
cat << EOF > community-marketplace.conf  
NAME        = "OpenNebula Community"
MARKET_MAD  = one
ENDPOINT    = "https://community-marketplace.opennebula.io/"
DESCRIPTION = "OpenNebula Community Marketplace"
EOF
```

Create a marketplace from that configuration file:
```bash
onemarket create community-marketplace.conf
```

Check if the community marketplace has been created:
```bash
onemarket list
```


