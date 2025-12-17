### To compile the code, you just need to 

module reset
module load cuda
./compile.sh

### But there are a few things you need to know in order to get the optimal performance for running AWP on Vista.

  1/ Add the -bynode flag when running the code using mpirun.
  2/ Add export OMPI_MCA_io=^ompio before running the job. This will significantly improve the performance if your case has a large IO.
 

### And here is an example job script,

awpexec=/scratch/08458/wz_tacc/AWP/awp-topo-cmake-gh/release/src/awp/pmcl3d
cd $SLURM_SUBMIT_DIR
echo STARTING `date`

module reset
module load cuda

export OMPI_MCA_io=^ompio

rm -r output_sfc
mkdir -p output_sfc
rm -r output_rec
mkdir -p output_rec
rm -r debug
mkdir -p debug
rm -r output_ckp
mkdir -p output_ckp

mpirun -np 1440 -bynode  $awpexec \
  -X 1536 -Y 2700 -Z 288,32,480 -x 16 -y 30 -G 3 \
  --TMAX 150.0 --DH 90 --DT 0.00075 \
  --NPC 0 --ND 40 --ARBC 0.92 \
  --NSRC 0,0,0 --SOURCEFILE source_txt \
  --IDYNA 0  --NVE 1 --NVAR 3 \
  --MEDIASTART 2 --INVEL mesh \
  --INTOPO topo_bin \
  -c output_ckp/CHKP --OUT output_sfc \
  --NTISKP 50 --WRITE_STEP 100 \
  --NBGX 1,1,1 --NEDX 13824,4608,1536 \
  --NBGY 1,1,1 --NEDY 24300,8100,2700 \
  --NBGZ 1,1,1 --NEDZ 1,1,1 \
  --FAC 1.0 --Q0 150. --EX 0.4 --FP 1.0 \
  --QSI 0.05 --QPQSR 2.0 --VMIN 250.0 --MAXVPVSR 10. --DMIN 1500. \
  --FOLLOWBATHY 1 --SoCalQ 0
echo ENDING `date`

