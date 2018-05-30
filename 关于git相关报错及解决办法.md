### git无法pull仓库refusing to merge unrelated histories
场景：远程项目A，本地项目B，想将B合并到A，git pull origin master时报错  
办法：git pull origin master --allow-unrelated-histories   
参考：  
1.https://stackoverflow.com/questions/37937984/git-refusing-to-merge-unrelated-histories-on-rebase  
2.https://blog.csdn.net/lindexi_gd/article/details/52554159  