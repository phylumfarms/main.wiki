
Les dates de dernières synchronisation peuvent être récupérées via l'ordre SQL suivant 

    select U.name , S.*
    from ml_subscription S join ml_user U on S.user_id=U.user_id
    Order by S.user_id, S.last_upload_time


A chaque synchronisation, la colonne "last_upload_time" est mise à jour si l'upload se passe bien. La base consolidée sait si l'upload c'est bien passé et donc met à jour "last_upload_time". 

A chaque synchronisation, la colonne "last_down_time" est alimentée par l'envoie par la base remote de la derniére date de bonne application du flux download sur la base remote. C'est à dire la synchronisation précédente. 

Donc a chaque synchronisation ou tout se passe bien, on a la date du dernier upload (last_upload_time) et la date de la synchronisation précédente (last_down_time)

***

Il faut supprimer tout les lignes d'un même User MobiLink sauf le dernier.

    select U.name , max(S.last_upload_time) , max(S.last_download_time) 
    from ml_subscription S join ml_user U on S.user_id=U.user_id
    group by U.name

***

**DRAFT** : Suppression d'un RemoteUser de la base consolidée.

S'en inspirer pour supprimer les lignes en trops dans ml_user

* ml_delete_user

    ALTER PROCEDURE "DBA"."ml_delete_user"(
        in @user		varchar( 128 ) )
    begin
        call ml_delete_user_state( @user );
        delete from ml_user where name = @user;
    end

* ml_delete_user_state
    
    ALTER PROCEDURE "DBA"."ml_delete_user_state"(
        in @user		varchar( 128 ) )
    begin
        declare @uid	integer;
        declare @rid	integer;
        declare @remote_id	varchar(128);
        
        declare remotes cursor for
    	select rid from ml_subscription
    	    where user_id = @uid;
        
        select user_id into @uid from ml_user where name = @user;
        if @uid is not null then
    	open remotes;
    	dbs: loop
    	    fetch remotes into @rid;
    	    if SQLCODE <> 0 then
    		leave dbs
    	    end if;
    	    delete from ml_subscription
    		where user_id = @uid and rid = @rid;
    	    if not exists (select * from ml_subscription
    		    where rid = @rid) then
    		select remote_id into @remote_id from ml_database where rid = @rid;
    		call ml_delete_remote_id(@remote_id);
    	    end if;
    	end loop;
    	close remotes;
        end if;
    end

* ml_delete_remote_id
    
    ALTER PROCEDURE "DBA"."ml_delete_remote_id"(
        in @remote_id	varchar(128) )
    begin
        declare @rid integer;
        
        select rid into @rid from ml_database where remote_id = @remote_id;
        delete from ml_subscription where rid = @rid;
        if SQLCODE < 0 then return endif;
        delete from ml_passthrough_status where remote_id = @remote_id;
        if SQLCODE < 0 then return endif;
        delete from ml_passthrough where remote_id = @remote_id;
        if SQLCODE < 0 then return endif;
        delete from ml_database where rid = @rid;
    end