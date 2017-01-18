## virtual inner base class instead of tag dispatching ?

```c++
class AlignFileInnerBase
{
    virtual void writeRecord();
    virtual void writeRecords();

};

class AlignFileInnerSam : public AlignFileInnerBase
{
    virtual void writeRecord();
    virtual void writeRecords();

};

class AlignFileInnerBam : public AlignFileInnerBase
{
    virtual void writeRecord();
    virtual void writeRecords();
};



class AlignFile
{

    AlignFileInnerBase *inner = nullptr;

    void writeRecord()
    {
        assert(inner != nullptr); 
        inner->writeRecord();
    }

    void writeRecords() // only one vtable lookup per batch
    {
        assert(inner != nullptr); 
        inner->writeRecords();
    }
};
```