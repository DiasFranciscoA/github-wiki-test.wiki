<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Inventory Item Consumption Data

  This struct is used as an argument when performing a call to the following functions

* [steam_inventory_exchange_items](../wiki#steam_inventory_exchange_items)

  and it contains the following details about an item consumption:

|Key|Type|Description|
|----|----|----|
|item_id|int64|A [steam_inventory_item_id](https://partner.steamgames.com/doc/api/ISteamInventory#SteamItemInstanceID_t) of an item to be consumed|
|quantity|real|How much of the said item is to be consumed|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Inventory Item Creation Data

  This struct is used as an argument when performing a call to the following functions

* [steam_inventory_exchange_items](../wiki#steam_inventory_exchange_items)
* [steam_inventory_generate_items](../wiki#steam_inventory_exchange_items-copy)
* [steam_inventory_start_purchase](../wiki#steam_inventory_start_purchase)

  and it contains the following details about an item creation/purchase:

|Key|Type|Description|
|----|----|----|
|item_def|int64|A [steam_inventory_item_def](https://partner.steamgames.com/doc/api/ISteamInventory#SteamItemDef_t) representing the item type|
|quantity|real|Number of items of type to be created|


<br><br>

---