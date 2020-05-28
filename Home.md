Welcome to the random-forest-regression-matlab-code wiki!

clear all
close all
clc
 
 
data=(csvread('GaussaianData_5.csv'));
% format long
% Input -> x, Output -> y
x1 = (data(1:1892,1));
x2 = minMax(data(1:1892,2));
x3 = minMax(data(1:1892,3));
y1 = (data(1:1892,end));
%x2=minMax(data(1:5190,3));
xTrain= [x1 x2 x3];
 
yTrain=minMax(y1);
%      yTest=minMax(y2);
rng default
 
 
minLS = optimizableVariable('minLS',[1,15],'Type','integer');
numPTS = optimizableVariable('numPTS',[1,size(xTrain,2)],'Type','integer');
maxNumSplits = optimizableVariable('MaxNumSplits',[1,10],'Type','integer');
%NumTrees = optimizableVariable('NumTrees',[1,1000],'Type','integer');
hyperparametersRF = [minLS; numPTS; maxNumSplits];
 
 
% 'UseParallel',true
results = bayesopt(@(params)oobErrRF(params,xTrain,yTrain,100),hyperparametersRF,...
    'AcquisitionFunctionName','expected-improvement-plus','Verbose',1, 'MaxObjectiveEvaluations',100);
zbest = bestPoint(results)
save('Optimized Variable', 'zbest')
% Mdl = fitrsvm(xTrain,yTrain,'BoxConstraint',zbest.box,'KernelScale',zbest.kern);
 
cv= cvpartition(length(xTrain),'kfold',5);
for i=1:5
    trainIdxs{i} = find(training(cv,i));
    testIdxs{i}  = find(test(cv,i));
     X = xTrain(trainIdxs{1,i},:);
     y2= y1(trainIdxs{1,i},:);    
     Xtest = xTrain(testIdxs{1,i},:);  
     y3= y1(testIdxs{1,i},:);
 
     Y=minMax(y2);
     y4=minMax(y3);
rng default  % 
 
Mdl = TreeBagger(500,X,Y,'Method','regression',...
    'MinLeafSize',zbest.minLS,...
    'NumPredictorstoSample',zbest.numPTS);
 
yfit= predict(Mdl,Xtest);
y5= denorm(yfit,min(y2),max(y2));
% yfit=y1*1000;
rmse{i}=sqrt(immse(y5,y3));
smape{i}=mean(abs(y5-y3)./(abs(y5)+abs(y3)));
 
% figure(i)
% plot(y3,'r')
% hold on
% plot(y5,'g')
end
 
RMSE=mean([rmse{1,1:5}])
SMAPE=mean([smape{1,1:5}])
save('Optimization1', 'zbest','RMSE', 'SMAPE')
clear all
close all
clc
 
 
data=(csvread('GaussaianData_5.csv'));
% format long
% Input -> x, Output -> y
x1 = (data(1:1892,1));
x2 = minMax(data(1:1892,2));
x3 = minMax(data(1:1892,3));
y1 = (data(1:1892,end));
%x2=minMax(data(1:5190,3));
xTrain= [x1 x2 x3];
 
yTrain=minMax(y1);
%      yTest=minMax(y2);
rng default
 
 
minLS = optimizableVariable('minLS',[1,15],'Type','integer');
numPTS = optimizableVariable('numPTS',[1,size(xTrain,2)],'Type','integer');
maxNumSplits = optimizableVariable('MaxNumSplits',[1,10],'Type','integer');
%NumTrees = optimizableVariable('NumTrees',[1,1000],'Type','integer');
hyperparametersRF = [minLS; numPTS; maxNumSplits];
 
 
% 'UseParallel',true
results = bayesopt(@(params)oobErrRF(params,xTrain,yTrain,100),hyperparametersRF,...
    'AcquisitionFunctionName','expected-improvement-plus','Verbose',1, 'MaxObjectiveEvaluations',100);
zbest = bestPoint(results)
save('Optimized Variable', 'zbest')
% Mdl = fitrsvm(xTrain,yTrain,'BoxConstraint',zbest.box,'KernelScale',zbest.kern);
 
cv= cvpartition(length(xTrain),'kfold',5);
for i=1:5
    trainIdxs{i} = find(training(cv,i));
    testIdxs{i}  = find(test(cv,i));
     X = xTrain(trainIdxs{1,i},:);
     y2= y1(trainIdxs{1,i},:);    
     Xtest = xTrain(testIdxs{1,i},:);  
     y3= y1(testIdxs{1,i},:);
 
     Y=minMax(y2);
     y4=minMax(y3);
rng default  % 
 
Mdl = TreeBagger(500,X,Y,'Method','regression',...
    'MinLeafSize',zbest.minLS,...
    'NumPredictorstoSample',zbest.numPTS);
 
yfit= predict(Mdl,Xtest);
y5= denorm(yfit,min(y2),max(y2));
% yfit=y1*1000;
rmse{i}=sqrt(immse(y5,y3));
smape{i}=mean(abs(y5-y3)./(abs(y5)+abs(y3)));
 
% figure(i)
% plot(y3,'r')
% hold on
% plot(y5,'g')
end
 
RMSE=mean([rmse{1,1:5}])
SMAPE=mean([smape{1,1:5}])
save('Optimization1', 'zbest','RMSE', 'SMAPE')
