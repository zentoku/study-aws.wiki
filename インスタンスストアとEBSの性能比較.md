理論上インスタンスストアのほうがEBSよりもパフォーマンスは高くなる**はず**。

ではあるものの、実験しなければ推測の域を出ない。

というわけで実験してみた。

コマンドはこちらを参考にさせていただいた。

http://qiita.com/ryuzee/items/4355f9a59d59f876bf31

使ったコマンド。もうすこし負荷をかけるべきだったかもしれない。しかし傾向を見る程度のことはできるだろう。

    fio --ioengine=libaio --iodepth=16 --direct=1 --size=10m --numjobs=16 --group_reporting --directory=/home/test --bs=16k --output=/home/ec2-user/result.txt --name=random-r70w30 --rw=randrw --rwmixread=70



## 結果

インスタンスタイプはm3.medium、両方ともスポットインスタンスを用いた。測定した結果のピックアップが以下である。

### インスタンスストア

    read : io=115968KB, bw=56903KB/s, iops=3556, runt=  2038msec
    write: io=47872KB, bw=23490KB/s, iops=1468, runt=  2038msec

### EBS

汎用SSD(GP2)の4GBである。

    read : io=115968KB, bw=39661KB/s, iops=2478, runt=  2924msec
    write: io=47872KB, bw=16372KB/s, iops=1023, runt=  2924msec


インスタンスストアのほうが有意に高速という結果が出た。有償のEBSに対して無料のサービスで勝るのだから十分だろう。要件にあっていれば積極的にインスタンスストアを用いていきたいと思わせる数字である。

ただ、4割程度しか差がなかったのも事実である。金に糸目をつけることなく高速化を図りたいということであれば、プロビジョンド IOPS SSDとEBS最適化を組み合わせたほうがより適切かもしれない。I2（ハイ I/O インスタンス）系のような強力なインスタンスストアを持てるインスタンスタイプを使うならともかく。


参考までに、今回の生ログを残す。

## スポットインスタンスのm3.medium（インスタンスストアバックド）で試した結果

    random-r70w30: (groupid=0, jobs=16): err= 0: pid=5921: Sun May  1 10:10:19 2016
      read : io=115968KB, bw=56903KB/s, iops=3556, runt=  2038msec
        slat (usec): min=2, max=1524.2K, avg=3166.26, stdev=23261.76
        clat (usec): min=125, max=624209, avg=42149.49, stdev=63605.02
         lat (usec): min=129, max=1716.8K, avg=45316.13, stdev=70892.90
        clat percentiles (usec):
         |  1.00th=[  227],  5.00th=[ 1256], 10.00th=[ 3664], 20.00th=[ 6496],
         | 30.00th=[ 8384], 40.00th=[11200], 50.00th=[14528], 60.00th=[19328],
         | 70.00th=[29824], 80.00th=[70144], 90.00th=[127488], 95.00th=[187392],
         | 99.00th=[272384], 99.50th=[305152], 99.90th=[485376], 99.95th=[569344],
         | 99.99th=[626688]
        bw (KB  /s): min=    9, max=10208, per=2.44%, avg=1389.98, stdev=1549.43
      write: io=47872KB, bw=23490KB/s, iops=1468, runt=  2038msec
        slat (usec): min=4, max=425442, avg=3117.07, stdev=14316.37
        clat (usec): min=136, max=465247, avg=39614.66, stdev=56335.59
         lat (usec): min=144, max=624172, avg=42732.12, stdev=61214.34
        clat percentiles (usec):
         |  1.00th=[  229],  5.00th=[ 1176], 10.00th=[ 4016], 20.00th=[ 6688],
         | 30.00th=[ 8640], 40.00th=[11072], 50.00th=[14272], 60.00th=[18048],
         | 70.00th=[26752], 80.00th=[73216], 90.00th=[120320], 95.00th=[168960],
         | 99.00th=[240640], 99.50th=[272384], 99.90th=[329728], 99.95th=[464896],
         | 99.99th=[464896]
        bw (KB  /s): min=   83, max= 4256, per=2.52%, avg=591.57, stdev=666.33
        lat (usec) : 250=1.44%, 500=1.52%, 750=0.73%, 1000=0.62%
        lat (msec) : 2=1.81%, 4=4.39%, 10=25.53%, 20=25.66%, 50=14.06%
        lat (msec) : 100=11.21%, 250=11.56%, 500=1.40%, 750=0.06%
      cpu          : usr=0.09%, sys=0.33%, ctx=8309, majf=0, minf=139
      IO depths    : 1=0.2%, 2=0.3%, 4=0.6%, 8=1.2%, 16=97.7%, 32=0.0%, >=64=0.0%
         submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
         complete  : 0=0.0%, 4=99.8%, 8=0.0%, 16=0.2%, 32=0.0%, 64=0.0%, >=64=0.0%
         issued    : total=r=7248/w=2992/d=0, short=r=0/w=0/d=0
         latency   : target=0, window=0, percentile=100.00%, depth=16

    Run status group 0 (all jobs):
       READ: io=115968KB, aggrb=56902KB/s, minb=56902KB/s, maxb=56902KB/s, mint=2038msec, maxt=2038msec
      WRITE: io=47872KB, aggrb=23489KB/s, minb=23489KB/s, maxb=23489KB/s, mint=2038msec, maxt=2038msec

    Disk stats (read/write):
      xvda: ios=6224/2617, merge=0/0, ticks=45520/16516, in_queue=62036, util=93.84%

## スポットインスタンスのm3.medium（EBSバックド）で試した結果

ストレージは汎用SSD(GP2)の4GBである。インスタンスストアが4GBのため合わせた。


    random-r70w30: (g=0): rw=randrw, bs=16K-16K/16K-16K/16K-16K, ioengine=libaio, io                                                                                                                                                                                                                                             depth=16
    ...
    random-r70w30: (g=0): rw=randrw, bs=16K-16K/16K-16K/16K-16K, ioengine=libaio, io                                                                                                                                                                                                                                             depth=16
    fio-2.1.5
    Starting 16 processes
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)
    random-r70w30: Laying out IO file(s) (1 file(s) / 10MB)

    random-r70w30: (groupid=0, jobs=16): err= 0: pid=5891: Sun May  1 10:20:36 2016
      read : io=115968KB, bw=39661KB/s, iops=2478, runt=  2924msec
        slat (usec): min=2, max=967785, avg=4293.73, stdev=14228.38
        clat (msec): min=1, max=1110, avg=63.48, stdev=35.63
         lat (msec): min=1, max=1114, avg=67.78, stdev=39.44
        clat percentiles (msec):
         |  1.00th=[    4],  5.00th=[   11], 10.00th=[   15], 20.00th=[   22],
         | 30.00th=[   60], 40.00th=[   68], 50.00th=[   73], 60.00th=[   78],
         | 70.00th=[   82], 80.00th=[   86], 90.00th=[   91], 95.00th=[   96],
         | 99.00th=[  109], 99.50th=[  119], 99.90th=[  178], 99.95th=[  190],
         | 99.99th=[ 1106]
        bw (KB  /s): min=   14, max= 4460, per=6.29%, avg=2494.08, stdev=906.72
      write: io=47872KB, bw=16372KB/s, iops=1023, runt=  2924msec
        slat (usec): min=3, max=77677, avg=4396.49, stdev=9009.07
        clat (msec): min=3, max=1029, avg=65.07, stdev=34.15
         lat (msec): min=3, max=1106, avg=69.46, stdev=36.75
        clat percentiles (msec):
         |  1.00th=[    6],  5.00th=[   13], 10.00th=[   17], 20.00th=[   23],
         | 30.00th=[   61], 40.00th=[   70], 50.00th=[   76], 60.00th=[   79],
         | 70.00th=[   83], 80.00th=[   87], 90.00th=[   93], 95.00th=[   99],
         | 99.00th=[  117], 99.50th=[  133], 99.90th=[  169], 99.95th=[  192],
         | 99.99th=[ 1029]
        bw (KB  /s): min=  731, max= 1671, per=6.43%, avg=1053.42, stdev=276.80
        lat (msec) : 2=0.06%, 4=1.07%, 10=2.63%, 20=15.16%, 50=5.22%
        lat (msec) : 100=72.68%, 250=3.14%, 2000=0.04%
      cpu          : usr=0.01%, sys=0.14%, ctx=9112, majf=0, minf=123
      IO depths    : 1=0.2%, 2=0.3%, 4=0.6%, 8=1.2%, 16=97.7%, 32=0.0%, >=64=0.0%
         submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
         complete  : 0=0.0%, 4=99.8%, 8=0.0%, 16=0.2%, 32=0.0%, 64=0.0%, >=64=0.0%
         issued    : total=r=7248/w=2992/d=0, short=r=0/w=0/d=0
         latency   : target=0, window=0, percentile=100.00%, depth=16

    Run status group 0 (all jobs):
       READ: io=115968KB, aggrb=39660KB/s, minb=39660KB/s, maxb=39660KB/s, mint=2924                                                                                                                                                                                                                                             msec, maxt=2924msec
      WRITE: io=47872KB, aggrb=16372KB/s, minb=16372KB/s, maxb=16372KB/s, mint=2924m                                                                                                                                                                                                                                             sec, maxt=2924msec

    Disk stats (read/write):
      xvda: ios=7070/2917, merge=0/0, ticks=59824/27092, in_queue=87124, util=95.62%

