# Round-2 numbers (generated from THIS run)

## B3 / B5  cost table
             component                                       quantity        value   unit                                       note
         preprocessing         lexical features (15) + StandardScaler 1.634825e-02 ms/URL                                        CPU
         preprocessing                   char n-gram TF-IDF transform 1.968709e-01 ms/URL                                        CPU
         preprocessing                 character encoding for DeepTCN 1.350885e-02 ms/URL                                        CPU
              training            TF-IDF fit + transform (train part) 1.497503e+02      s                          575,407 URLs, CPU
              training                                 SGD branch fit 1.127193e+01      s                                        CPU
              training                           Isolation Forest fit 3.599917e+00      s                                        CPU
              training               meta-learner (Random Forest) fit 2.456689e+00      s                            validation part
              training                  DeepTCN, one epoch (measured) 1.533865e+02      s     batch 512; the main run used 10 epochs
              training     DeepTCN, 10 epochs (= 10 x measured epoch) 1.533865e+03      s                                   estimate
              training                        DeepTCN peak GPU memory 1.112287e+03    MiB                                           
AL update (500 labels)                                SGD partial_fit 5.765590e+01     ms                                           
AL update (500 labels)                    DeepTCN fine-tune, 2 epochs 2.405317e-01      s                                           
AL update (500 labels)          meta-learner refit on validation part 3.593979e+00      s                                           
AL update (500 labels)       re-score validation part (SGD + DeepTCN) 8.455900e+00      s                               123,301 URLs
             inference                        DeepTCN batch 1, device 1.140990e+00 ms/URL                                       cuda
             inference                           DeepTCN batch 1, CPU 1.770400e+00 ms/URL                                           
             inference                             DeepTCN parameters 4.392980e+05  count                                           
            DistilBERT                                     parameters 6.695424e+07  count                                           
            DistilBERT   inference batch 1 incl. tokenisation, device 1.085820e+01 ms/URL                 cuda, fp16 autocast on GPU
            DistilBERT inference batch 128 incl. tokenisation, device 1.877383e+00 ms/URL                 cuda, fp16 autocast on GPU
            DistilBERT inference batch 512 incl. tokenisation, device 2.345393e+00 ms/URL                 cuda, fp16 autocast on GPU
            DistilBERT                         inference batch 1, CPU 3.696823e+01 ms/URL                                       fp32
            DistilBERT                      training step (batch 128) 1.014143e+00      s                     measured over 20 steps
            DistilBERT    training, 1 epoch on the full training part 4.559585e+03      s ESTIMATE = measured step x steps per epoch
            DistilBERT                       training peak GPU memory 3.856758e+03    MiB                                           

## B4  adaptation window
                            tag          detect_delay               window_len           window_fn       window_f1   window_recall fn_share_in_window        post_fn_noAL           post_fn_AL     AL_after_f1 forgetting_validation forgetting_holdout
          ADWIN/DDM, all labels   551.0000 ± 640.8978     1052.0000 ± 640.8978  132.2000 ± 80.6765 0.7806 ± 0.0144 0.6455 ± 0.0180    0.0818 ± 0.0664 5211.0000 ± 46.0597 1752.0000 ± 226.5381 0.9314 ± 0.0097       0.0386 ± 0.0103    0.0036 ± 0.0017
          ADWIN/DDM, 10% labels  3393.6000 ± 737.1427     3894.6000 ± 737.1427 562.4000 ± 118.1749 0.7793 ± 0.0047 0.6471 ± 0.0065    0.3519 ± 0.0613 5168.6000 ± 28.1034  1589.0000 ± 81.9878 0.9487 ± 0.0015       0.0602 ± 0.0114    0.0062 ± 0.0011
           ADWIN/DDM, 1% labels 9229.0000 ± 5036.1646 -21954.0000 ± 40429.0798 682.4000 ± 872.8999 0.7808 ± 0.0022 0.6482 ± 0.0029    0.3163 ± 0.3563 5160.4000 ± 37.7796 2234.0000 ± 675.5923 0.9276 ± 0.0366       0.0577 ± 0.0206    0.0042 ± 0.0041
                  label-free PH    465.8000 ± 91.8488       966.8000 ± 91.8488   120.4000 ± 5.3198 0.7814 ± 0.0170 0.6480 ± 0.0207    0.0794 ± 0.0105 5171.2000 ± 72.1263 1538.8000 ± 225.5210 0.9382 ± 0.0077       0.0337 ± 0.0038    0.0032 ± 0.0004
label-free PH, label delay 1000    465.8000 ± 91.8488      1966.8000 ± 91.8488  288.2000 ± 11.1893 0.7804 ± 0.0072 0.6480 ± 0.0087    0.1737 ± 0.0169 5164.2000 ± 80.6269 1672.4000 ± 183.1811 0.9379 ± 0.0065       0.0353 ± 0.0105    0.0034 ± 0.0007
label-free PH, label delay 5000    465.8000 ± 91.8488      5966.8000 ± 91.8488  950.2000 ± 15.0897 0.7785 ± 0.0037 0.6455 ± 0.0049    0.4332 ± 0.0278 5190.4000 ± 69.3095 2199.8000 ± 126.9260 0.9359 ± 0.0055       0.0369 ± 0.0073    0.0034 ± 0.0006
    ADWIN/DDM, label delay 5000   551.0000 ± 640.8978     6052.0000 ± 640.8978  948.8000 ± 97.7507 0.7798 ± 0.0041 0.6471 ± 0.0056    0.4554 ± 0.1088 5190.2000 ± 70.0621 2168.0000 ± 469.1839 0.9368 ± 0.0187       0.0401 ± 0.0151    0.0033 ± 0.0016

## B4  label budget
        tag        detect_delay           window_fn     AL_after_f1    AL_after_auc forgetting_validation forgetting_holdout
 budget 100 551.0000 ± 640.8978 166.2000 ± 100.1184 0.8672 ± 0.0235 0.9727 ± 0.0087       0.0071 ± 0.0023    0.0006 ± 0.0003
 budget 250 551.0000 ± 640.8978  152.0000 ± 91.1866 0.8641 ± 0.0112 0.9784 ± 0.0048       0.0065 ± 0.0026    0.0009 ± 0.0003
 budget 500 551.0000 ± 640.8978  132.2000 ± 80.6765 0.9310 ± 0.0109 0.9890 ± 0.0028       0.0366 ± 0.0108    0.0035 ± 0.0016
budget 1000 551.0000 ± 640.8978   90.0000 ± 59.8038 0.9570 ± 0.0094 0.9939 ± 0.0016       0.0410 ± 0.0233    0.0059 ± 0.0030

## A3  hybrid at realistic prevalence
                model  prevalence   TPR    FPR  precision  precision_conservative  false_alarms_per_100k  missed_phishing_per_100k  flagged_per_100k
Hybrid (GramBeddings)       0.001 0.979 0.0119     0.0761                  0.0712              1188.4316                    2.0980         1286.3337
Hybrid (GramBeddings)       0.010 0.979 0.0119     0.4539                  0.4362              1177.7250                   20.9796         2156.7454
Hybrid (GramBeddings)       0.050 0.979 0.0119     0.8124                  0.8013              1130.1402                  104.8981         6025.2421
Hybrid (GramBeddings)       0.100 0.979 0.0119     0.9014                  0.8949              1070.6591                  209.7961        10860.8630
Hybrid (GramBeddings)       0.500 0.979 0.0119     0.9880                  0.9871               594.8106                 1048.9806        49545.8301

## Reminders
- Report forgetting_holdout (pre-drift evaluation URLs) as the primary forgetting number; keep forgetting_validation only for comparison with the first draft.
- If the de-duplicated / domain-grouped numbers are lower than the headline numbers, say so in Section VI-E and the abstract.
- If DistilBERT latency is not much higher than the DeepTCN on GPU, soften the 'lightweight' claim; the CPU and memory rows are the fair comparison for a browser setting.