## Examples

### plot

`python -m dlotter plot -p w10m -a dk -d /home/$USER/tmp/data/nea/2022122004/ --prefix 0 --verbose`
<img src="https://fu-shares.s3.eu-central-1.amazonaws.com/W10M_0.png" alt="drawing" width="500px"/>

`python -m dlotter plot -p lmhc -a europe -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p slp -a neu -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p precip -a neu -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p td2m -a sjalland -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p tcc -a neu -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p z -a tas -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


`python -m dlotter plot -p t2m:w10m:z -a tas -d /home/$USER/tmp/data/nea/2021113009/ --prefix 0 --verbose`


### plotdiff

`python -m dlotter plotdiff -p w10m -a sgl -d (/home/$USER/tmp/data/exp1/2021113009/,/home/$USER/tmp/data/exp2/2021113009/) --prefix 0 --verbose`


`python -m dlotter plotdiff -p t2m -a nkb -d (/home/$USER/tmp/data/exp1/2021113009/,/home/$USER/tmp/data/exp2/2021113009/) --prefix 0 --verbose -l 5`


`python -m dlotter plotdiff -p z -a tas -d (/home/$USER/tmp/data/exp1/2021113009/,/home/$USER/tmp/data/exp2/2021113009/) --prefix 0 --verbose -l 5 -e (exp1_name,exp2_name)`


`python -m dlotter plotdiff -p z -a tas -d (/home/$USER/tmp/data/exp1/2021113009/,/home/$USER/tmp/data/exp2/2021113009/) --prefix 0 --verbose -l 5 -e (exp1_name,exp2_name) -o /home/$USER/tmp/plotdiff/exp1_vs_2/`
