    function myCreatePed()
        --Obtain the hash of the model we want
        local Hash = GetHashKey( "s_f_y_cop_01" )
        
        --If the model is not loaded, load it
        if not HasModelLoaded( Hash ) then
            RequestModel( Hash )
        end

        --Find the position of our local player
        local Coords = GetEntityCoords( GetPlayerPed( -1 ) )
        local Ped = CreatePed( 6, Hash, Coords.x, Coords.y, Coords.z, 0.0, false, true )

        --Let's give our ped a weapon
        local WeaponHash = GetHashKey( "WEAPON_NIGHTSTICK" )
        GiveWeaponToPed( Ped, WeaponHash, -1, false, true )
    end
