使用phonolammps计算声子谱:
1. 结构优化,根据minimize.lmp文件进行结构优化,得到优化后的结构:mini.lmp
2. 准备力常数输入文件in.lammps,和结构优化文件类似
3. 使用phononlammps计算力常数:
bash:   phonolammps in.lammps -c POSCAR --dim 10 10 1
得到FORCE_CONSTANTS即为力常数文件
4. 准备band.conf文件
5. 使用phonopy得到声子谱
bash:   phonopy -c POSCAR band.conf -p -s  --readfc
6. 
bash:   phonopy-bandplot --gnuplot band.yaml > band.txt
