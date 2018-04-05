# GIT Actions   

# get the repo   
git clone ssh://git@github.com/MichaelFritsch/Samples   

git config user.name "name"   
git config user.email "email"   
git Status   
git log   
   --oneline    
   --oneline --README (1)   
   --author=name   
   --author $(git config --get user.name) (1)   
   --since '1 day ago'   
