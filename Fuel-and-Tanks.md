# Fuel transfer and editable tanks

**Fuel Links Pump** transfers fuel using a connected shaft and selected resource systems. Confirm its source/destination, open flow paths and shaft direction. Positive and negative shaft RPM can reverse the transfer direction. The pump needs real drive power.

**Fuel Links Valve** connects configured fuel paths when open. A closed valve or tank flow permission can block transfer even if the aircraft contains fuel. Avoid linking a system to itself unintentionally.

The **FS Editable Tank 16/32/64** parts use stock-derived editable fuselage geometry and native fuel-tank behavior. The numbers describe geometry resolution; they are not fuel-capacity values. Shape and size determine the usable volume/capacity. Select the intended fuel, fill and fuel system using the normal editor controls.

Editable tanks are under **FUS**. They remain paintable and retain their original part identities. Rocket/RCS engines draw only from eligible open tanks in the selected system; merely placing a tank nearby is not a valid connection.

Save the aircraft after configuring systems and compare filled mass with the mass used by the hover tuning helper.

For buoyant aircraft, the separate editable **Lift Cell** and **Pressure Gas Tank** parts are described in [Airships and Gas Systems](Airships-and-Gas-Systems). They use atmospheric gas settings and a signed valve input.
