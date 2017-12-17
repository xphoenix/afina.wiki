# Flat Combine
Оригинальная публикация алгоритма: https://www.cs.bgu.ac.il/~hendlerd/papers/flat-combining.pdf
Оригинальная реализация авторов алгоритма: https://github.com/mit-carbon/Flat-Combining

*код не копировать*: он, в любом случае, написан весьма примечательным образом под статью. Посмотреть и зацинить, конечно, стоит. А вот ```copy&paste``` технику я бы в этом случае не рекоммендовал

# Задача
Реализовать технику поверх std::map контейнера как реализацию интерфейса ```Storage```. Посмотреть на изменение производительности по сравнению с остальными реализациями хранилищ из проекта (global_lock, shared_lock, stripped_lock)

Для организации ThreadLocalStorage, доступного другим потокам можно использовать готовые примитивы из ```pthread``` - ```pthread_key_create```, ```pthread_getspecific``` и ```pthread_setspecific```

Один из возможных способов реализовать алгоритм написан ниже. Основное преимущество такого похода в том, что весь сложный код к барьерами памяти можно сосредоточить в одном месте:
```
template <typename Slot> class FlatCombineStrategy {
protected:
   // Возвращает thread_local слот, если такого еще нет - создает его
   Slot *get_slot();

   // Помечает слот как активный но не выполненный, добавляет его в очередь, если надо и начинает ждать
   // его выполнения переодически пытаясь стать комбайнером
   void apply(Slot &slot);

   // Функция, которая применяет очередь слотов между [begin, end) к структуре данных
   virtual void flat_combine(Slot *begin, Slot *end) = 0;

private:
   std::atomic<uint64_t> _lock;
   std::atomic<Slot *> _queue;
   ThreadLocal<Slot *> _tls_slot;
}

class StorageSlot {
  bool active;
  bool complete;
  StorageSlot *next;

  int opcode; // put, set, delete, e.t.c
  std::string *key;
  std::string *value;
}

class FlatCombineStorage : public FlatCombineStrategy<StorageSlot>, Storage {
public:
    void Put(const std::string &key, const std::string &value) {
        StorageSlot *slot = get_slot();
        slot.opcode = OpCode::Put;
        slot.key = &key;
        slot.value = &value;

        FlatCombine::apply(*slot);
        assert(slot.comlete);
        assert(slot.active);

        bool result = (*slot.value == value);
        slot.active = false;
        return result;
    }

    .... 
protected:
    void flat_combine(Slot *begin, Slot *end) override {
        for (Slot *p = begin; p != end; p = p->next) {
            ....
        }
    }

private: 
   std::map<std::string, std::string> _data;
}
```

# Тесты
Как и в большистве случаев многопоточного кода - тесты руками