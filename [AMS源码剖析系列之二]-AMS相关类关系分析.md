通过上一节的讲解我们了解了AMS的创建过程，那么AMS是如何和应用进程通信的呢？实际上，AMS和应用进程的通信是基于Binder实现的，这一节我们就来介绍一下AMS相关的类结构及通信过程。

#### AMS相关类结构
AMS相关类结构继承和实现关系如下图所示：这张图就是AMS类结构的核心，我们下面的内容都会围绕着这张图来讲解。<br/>

<img src="http://pcayc3ynm.bkt.clouddn.com/ams_%E5%85%B3%E7%B3%BB.jpg"/><br/>

IActivityManager接口继承自IInterface，看到IInterface，你是不是想到了什么？我们在用AIDL进行进程间通信的时候，通过AIDL文件定义的接口生成的java文件是不是也是继承自IInterface接口。是的，这说明了IActivityManager就是系统定义的进程间通信接口，只不过系统没有用AIDL文件去生成，而是直接实现的。这也说明了通过binder进行通信，AIDL并不是必需品，他只不过是为了生成特定形式的java文件。<br/>
好了，既然IActivityManager接口跟binder相关，那么它里面的方法不用想也知道都是进程间通信的方法，我们看它的源码：
```
public interface IActivityManager extends IInterface {
    public int startActivity(IApplicationThread caller, String callingPackage, Intent intent,
                             String resolvedType, IBinder resultTo, String resultWho, int requestCode, int flags,
                             ProfilerInfo profilerInfo, Bundle options) throws RemoteException;
    public int startActivityAsUser(IApplicationThread caller, String callingPackage, Intent intent,
                                   String resolvedType, IBinder resultTo, String resultWho, int requestCode, int flags,
                                   ProfilerInfo profilerInfo, Bundle options, int userId) throws RemoteException;
    public int startActivityAsCaller(IApplicationThread caller, String callingPackage,
                                     Intent intent, String resolvedType, IBinder resultTo, String resultWho, int requestCode,
                                     int flags, ProfilerInfo profilerInfo, Bundle options, boolean ignoreTargetSecurity,
                                     int userId) throws RemoteException;
    public WaitResult startActivityAndWait(IApplicationThread caller, String callingPackage,
                                           Intent intent, String resolvedType, IBinder resultTo, String resultWho,
                                           int requestCode, int flags, ProfilerInfo profilerInfo, Bundle options,
                                           int userId) throws RemoteException;
    public int startActivityWithConfig(IApplicationThread caller, String callingPackage,
                                       Intent intent, String resolvedType, IBinder resultTo, String resultWho,
                                       int requestCode, int startFlags, Configuration newConfig,
                                       Bundle options, int userId) throws RemoteException;
    public int startActivityIntentSender(IApplicationThread caller,
                                         IntentSender intent, Intent fillInIntent, String resolvedType,
                                         IBinder resultTo, String resultWho, int requestCode,
                                         int flagsMask, int flagsValues, Bundle options) throws RemoteException;
    public int startVoiceActivity(String callingPackage, int callingPid, int callingUid,
                                  Intent intent, String resolvedType, IVoiceInteractionSession session,
                                  IVoiceInteractor interactor, int flags, ProfilerInfo profilerInfo, Bundle options,
                                  int userId) throws RemoteException;
    public boolean startNextMatchingActivity(IBinder callingActivity,
                                             Intent intent, Bundle options) throws RemoteException;
    public int startActivityFromRecents(int taskId, Bundle options)
            throws RemoteException;
    public boolean finishActivity(IBinder token, int code, Intent data, int finishTask)
            throws RemoteException;
    public void finishSubActivity(IBinder token, String resultWho, int requestCode) throws RemoteException;
    public boolean finishActivityAffinity(IBinder token) throws RemoteException;
    public void finishVoiceTask(IVoiceInteractionSession session) throws RemoteException;
    public boolean releaseActivityInstance(IBinder token) throws RemoteException;
    public void releaseSomeActivities(IApplicationThread app) throws RemoteException;
    public boolean willActivityBeVisible(IBinder token) throws RemoteException;
    public Intent registerReceiver(IApplicationThread caller, String callerPackage,
                                   IIntentReceiver receiver, IntentFilter filter,
                                   String requiredPermission, int userId) throws RemoteException;
    public void unregisterReceiver(IIntentReceiver receiver) throws RemoteException;
    public int broadcastIntent(IApplicationThread caller, Intent intent,
                               String resolvedType, IIntentReceiver resultTo, int resultCode,
                               String resultData, Bundle map, String[] requiredPermissions,
                               int appOp, Bundle options, boolean serialized, boolean sticky, int userId) throws RemoteException;
    public void unbroadcastIntent(IApplicationThread caller, Intent intent, int userId) throws RemoteException;
    public void finishReceiver(IBinder who, int resultCode, String resultData, Bundle map,
                               boolean abortBroadcast, int flags) throws RemoteException;
    public void attachApplication(IApplicationThread app) throws RemoteException;
    public void activityResumed(IBinder token) throws RemoteException;
    public void activityIdle(IBinder token, Configuration config,
                             boolean stopProfiling) throws RemoteException;
    public void activityPaused(IBinder token) throws RemoteException;
    public void activityStopped(IBinder token, Bundle state,
                                PersistableBundle persistentState, CharSequence description) throws RemoteException;
    public void activitySlept(IBinder token) throws RemoteException;
    public void activityDestroyed(IBinder token) throws RemoteException;
    public void activityRelaunched(IBinder token) throws RemoteException;
    public void reportSizeConfigurations(IBinder token, int[] horizontalSizeConfiguration,
                                         int[] verticalSizeConfigurations, int[] smallestWidthConfigurations)
            throws RemoteException;
    public String getCallingPackage(IBinder token) throws RemoteException;
    public ComponentName getCallingActivity(IBinder token) throws RemoteException;
    public List<IAppTask> getAppTasks(String callingPackage) throws RemoteException;
    public int addAppTask(IBinder activityToken, Intent intent,
                          ActivityManager.TaskDescription description, Bitmap thumbnail) throws RemoteException;
                          //... 还有很多方法，我们就不再一一展示出来了
}
```
可见，这些方法都抛出了RemoteException，这也说明了这些方法都是提供给进程间通信的方法。<br/>

既然是Binder通信，那么必然会有两个Binder相关类扮演着Stub和Proxy的角色，Stub继承自Binder并且实现了IActivityManager，Proxy实现了IActivityManager接口，是的，就是图中ActivityManagerNative和ActivityManagerProxy两个类了。<br/>
下面我们分别看这两个类的源码：<br/>
由于IActivityManager接口中定义的方法数太多，大概三百七十多个，所以这两个实现类的代码非常多，ActivityManagerNative是个抽象类，负责将客户端调用的方法在onTransact()中根据code区分读取，它并没有实现IActivityManager中的三百多个方法，而是交给ActivityManagerService来实现了。ActivityManagerProxy则负责客户端实现三百多个方法，实现的原理就是将调用的方法信息通过Parcel持久化到内存，然后传到服务端。我们将这些方法实现先省略掉，只保留Binder相关和一些重要的方法，代码如下，先看ActivityManagerNative，即Stub角色：
```
public abstract class ActivityManagerNative extends Binder implements IActivityManager{
  /**
   * Cast a Binder object into an activity manager interface, generating
   * a proxy if needed.
   */
  static public IActivityManager asInterface(IBinder obj) {
      if (obj == null) {
          return null;
      }
      IActivityManager in =
          (IActivityManager)obj.queryLocalInterface(descriptor);
      if (in != null) {
          return in;
      }

      return new ActivityManagerProxy(obj);
  }

  /**
   * Retrieve the system's default/global activity manager.
   */
  static public IActivityManager getDefault() {
      return gDefault.get();
  }

  @Override
  public boolean onTransact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException {

      //... 省略掉通过code调用读取Parcel相关代码
  }

  public IBinder asBinder() {
    return this;
  }

  //标注1
  private static final Singleton<IActivityManager> gDefault = new Singleton<IActivityManager>() {
      protected IActivityManager create() {
          IBinder b = ServiceManager.getService("activity");
          if (false) {
              Log.v("ActivityManager", "default service binder = " + b);
          }
          IActivityManager am = asInterface(b);
          if (false) {
              Log.v("ActivityManager", "default service = " + am);
          }
          return am;
      }
  };
}
```
可以看到，经过精简的ActivityManagerNative跟我们平常用Binder通信的时候基本一模一样，onTransact()方法负责接收客户端跨进程发送过来的数据，通过code区分不同的方法。看标注1处，gDefault是一个懒汉式的单例实现，调用Singleton的get()方法将会获取AcvityManagerService实例。<br/>
我们接着看ActivityManagerProxy类，我只将startActivity方法实现展示出来，其他三百多个方法省略：
```
class ActivityManagerProxy implements IActivityManager {
  public ActivityManagerProxy(IBinder remote)
  {
      mRemote = remote;
  }

  public IBinder asBinder()
  {
      return mRemote;
  }

  public int startActivity(IApplicationThread caller, String callingPackage, Intent intent,
        String resolvedType, IBinder resultTo, String resultWho, int requestCode,
        int startFlags, ProfilerInfo profilerInfo, Bundle options) throws RemoteException {
    Parcel data = Parcel.obtain();
    Parcel reply = Parcel.obtain();
    data.writeInterfaceToken(IActivityManager.descriptor);
    data.writeStrongBinder(caller != null ? caller.asBinder() : null);
    data.writeString(callingPackage);
    intent.writeToParcel(data, 0);
    data.writeString(resolvedType);
    data.writeStrongBinder(resultTo);
    data.writeString(resultWho);
    data.writeInt(requestCode);
    data.writeInt(startFlags);
    if (profilerInfo != null) {
        data.writeInt(1);
        profilerInfo.writeToParcel(data, Parcelable.PARCELABLE_WRITE_RETURN_VALUE);
    } else {
        data.writeInt(0);
    }
    if (options != null) {
        data.writeInt(1);
        options.writeToParcel(data, 0);
    } else {
        data.writeInt(0);
    }
    //标注1
    mRemote.transact(START_ACTIVITY_TRANSACTION, data, reply, 0);
    reply.readException();
    int result = reply.readInt();
    reply.recycle();
    data.recycle();
    return result;
}

  //... 省略IActivityManager其他方法实现

}
```
可以看到，除去实现IActivityManager的方法之外，我们的ActivityManagerProxy类是多么的干净。当我们在客户端调用startActivity方法时，最终将会走到ActivityManagerProxy的startActivity()，并将数据存储到Parcel里面，在标注1处执行transact()方法发送给服务端，也就是我们的SystemServer进程，然后通过底层Binder实现，最终会到ActivityManagerNative的onTrancst()方法，根据code确定请求的方法，交由方法的真正实现者ActivityManagerService的处理，处理完成后将结果返回给远程Binder，也就是我们的客户端。好了，现在看我们的猪脚-ActivityManagerService，ActivityManagerService继承自ActivityManagerNative，并且实现了IActivityManager定义的三百多个方法，这个代码有点长，我就不再贴出来了，到后面我们讲解到哪个方法的时候再去看源码。现在只需要知道，我们在客户端调用的IActivityManager中的方法都会经过ActivityManagerProxy通过Binder传输到服务端，通过并给其返回值。而服务端的这些方法的具体实现就是ActivityManagerService了。<br/>
#### 总结
通过以上分析我们知道了IActivityManager、ActivityManagerNative、ActivityManagerProxy、ActivityManagerService之间的关系，实际上就是Binder通信的几个角色。了解了这些之后，我们再去看四大组件与AMS之间的调用就会清晰很多。