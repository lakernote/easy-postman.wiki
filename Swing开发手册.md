## AsyncTaskExecutor

`AsyncTaskExecutor` 是一个专门为 Swing 应用设计的异步任务执行工具，用于解决在 EDT（Event Dispatch Thread）中执行耗时操作导致界面卡顿的问题。

### 核心特性

- ✅ **避免 EDT 阻塞**：耗时操作在后台线程执行
- ✅ **线程安全的 UI 更新**：自动在 EDT 中执行 UI 更新
- ✅ **灵活的 API**：支持多种使用方式
- ✅ **完善的错误处理**：统一的异常处理机制
- ✅ **线程池支持**：可选使用共享线程池
- ✅ **构建器模式**：支持链式调用

```java
// 无返回值的异步任务
AsyncTaskExecutor.execute(
    () -> {
        // 后台线程：执行耗时操作
        saveDataToFile(data);
    },
    () -> {
        // EDT线程：更新UI
        showSuccessMessage("保存成功");
    },
    error -> {
        // EDT线程：处理错误
        showErrorMessage("保存失败: " + error.getMessage());
    }
);

// 有返回值的异步任务
AsyncTaskExecutor.execute(
    () -> {
        // 后台线程：执行耗时操作并返回结果
        return loadDataFromFile();
    },
    result -> {
        // EDT线程：使用结果更新UI
        displayData(result);
    },
    error -> {
        // EDT线程：处理错误
        showErrorMessage("加载失败: " + error.getMessage());
    }
);

// 构建器模式（推荐复杂场景）
AsyncTaskExecutor.builder()
    .threadName("WorkspaceLoader")           // 设置线程名
    .useThreadPool()                         // 使用线程池
    .backgroundTask(() -> {                  // 后台任务
        return loadWorkspaceData();
    })
    .onSuccess(data -> {                     // 成功回调
        updateWorkspaceUI(data);
    })
    .onError(error -> {                      // 错误回调
        showErrorDialog(error);
    })
    .onFinally(() -> {                       // 最终回调（总是执行）
        hideLoadingIndicator();
    })
    .execute();

// 大任务：使用独立线程
AsyncTaskExecutor.execute(
    () -> loadLargeFile(),
    ...
);

// 频繁的小任务：使用线程池
AsyncTaskExecutor.executeWithPool(
    () -> validateInput(),
    ...
);
```
