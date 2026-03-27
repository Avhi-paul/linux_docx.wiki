Parameter file
# What is the location of the data file and control file?
## <img width="753" height="405" alt="image" src="https://github.com/user-attachments/assets/fbb5231a-4b6e-4a3a-be07-d8d5a63ede31" />

# If I want to know where is the parameter file and password file?
## <img width="735" height="266" alt="image" src="https://github.com/user-attachments/assets/17368199-bacb-4407-8b44-e65da9498136" />

# If I want to remove the pfile then we have to go to the dbs home location then   rm pfile name (initprod.ora), then ls -rtl we all know that pfile start from init.

# If I want to get back my pfile then we have to go the sql area create pfile from spfile;  vi initprod.ora inside that there is one SGA area.

If I have pfile but I don't have spfile so we can create the spfile. so can rename the spfile mv spfileprod.ora spfileprod.ora_2026.01.01

# if i want to create the spfile. create spfile from pfile; (if the database is already start with spfile then we can not create spfile, if the databse is already start with spfile I have to shutdown the database **shu immediate** with that, if the database is shutdown then we can create pfile or spfile.


# When we start the database it has involved 3 process
i) startup no mount
ii) startup mount
iii) startup open
## <img width="455" height="336" alt="image" src="https://github.com/user-attachments/assets/f7f1677d-656f-4012-a69b-3bd5ddab336c" />
if i want to know my database is start in which parameter file
## <img width="877" height="135" alt="image" src="https://github.com/user-attachments/assets/9c01f9f7-0801-455a-a25e-a256859246b7" />
If i want to show my spfile parameter then in the value part it is showing the location of my spfile, if the value is null then the database is start with pfile (show parameter pfile)

If i want to see the control file parameter 
## <img width="877" height="197" alt="image" src="https://github.com/user-attachments/assets/ab948a7f-b77e-4144-b321-75d7dcc2ccfe" />
it will display the location of control file.

# if i want to see what are the parameter that is called table 
## <img width="736" height="491" alt="image" src="https://github.com/user-attachments/assets/0655aa0e-a1ef-449e-b498-394431e588cf" />
## <img width="632" height="442" alt="image" src="https://github.com/user-attachments/assets/6d65bde6-0d0d-432f-ba05-61efe483e4d8" />
 
# Dynamic view- dynamic view gets record or data from control file whereas static view gets data from the data file. That's why dynamic view we can execute even if the database is in mount state, but static view we can not execute even when it is mount state, it can be executed only when the database is in open state.

# if i want to see how many views are there in our database? there are 4690 views 
## <img width="577" height="521" alt="image" src="https://github.com/user-attachments/assets/633b3a04-c6fd-4364-883f-8a79505e0382" />

# if i want to know what are my datafile
## <img width="515" height="312" alt="image" src="https://github.com/user-attachments/assets/36134b44-441b-4a37-b0e8-85ddf8d66a2c" />
## <img width="615" height="331" alt="image" src="https://github.com/user-attachments/assets/c8ca0fcd-6a52-4883-8acb-adec3511f9b7" />
## <img width="610" height="268" alt="image" src="https://github.com/user-attachments/assets/c922ca10-e6fd-4e5d-bf1c-cc32b229869e" />

# We can see all the v$ views in the mount state
## <img width="792" height="532" alt="image" src="https://github.com/user-attachments/assets/c7f7214b-cac2-4f12-bfd7-d8027e652f28" />
# if i want to know which is dynamic view? 875 dynamic view which starts with v$
## <img width="857" height="548" alt="image" src="https://github.com/user-attachments/assets/fc4780f4-9819-4f14-b3f4-93d3a9598011" />
if i want to know which is static view?  1012 static view
## <img width="691" height="587" alt="image" src="https://github.com/user-attachments/assets/ba5db327-41b5-4ecf-97dc-955f8f3badd5" />

# If i want to see the redolog name 
## <img width="487" height="172" alt="image" src="https://github.com/user-attachments/assets/0c13ae71-34aa-4c1b-b412-0ed89ab76b78" />
# if i want to know the instance name so that there is a view v$instance
## <img width="715" height="552" alt="image" src="https://github.com/user-attachments/assets/ca00fe7e-6f21-46ba-be8a-06c330e9ee9f" />

# in the database how many users are there?
## <img width="472" height="387" alt="image" src="https://github.com/user-attachments/assets/48e7e105-e330-43de-b924-ac82a8ef1cec" />
# if i want to see are there any current SCN or not?
## <img width="521" height="453" alt="image" src="https://github.com/user-attachments/assets/4a3872da-372a-4382-bed8-6e3fb4224751" />
# if i want to know in my database how many groups and logs are there so that there is a view desc v$log

# what is the location of the control file
<img width="943" height="421" alt="image" src="https://github.com/user-attachments/assets/5f529518-eada-4b9b-8a14-98dcd0854abe" />






